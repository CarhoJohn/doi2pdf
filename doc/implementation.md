# 原理与实现细节

## 文献创建与 PDF 获取

`add-doi` 默认使用 Zotero 内置标识符翻译器保存或复用元数据，再单独获取 PDF。
`10.1146` 使用 Crossref 补充 Annual Reviews 元数据，不以其出版社字段选择路线；
API 不可用时回退到 identifier 翻译器，返回的 DOI 不匹配或题录无效时会报错。
其他前缀创建父条目前不由插件主动查询 Crossref。
并发的同一 DOI 导入共享元数据创建任务，同一条目的
全文请求也共享下载任务。已有可访问的 PDF 直接复用；网页快照和丢失的文件不算成功。

常规下载和出版社备用路线都先保存临时文件，再统一校验和导入。
即使常规下载晚到，也只保存一份 PDF，晚到文件在任务结束后清理。

## DOI 前缀与出版社路线

前缀先验编译在插件中，首次安装无需导入数据库：

| 前缀      | 系列或出版社路线    | 下载处理                                         |
| --------- | ------------------- | ------------------------------------------------ |
| `10.1038` | Nature 系列         | Nature 官网备用路线                              |
| `10.1016` | Cell Press 候选     | 检查已知期刊信息；确认非 Cell 的期刊使用常规路线 |
| `10.1126` | Science 系列        | Science 系列浏览器路线；核验页面 DOI 和官网地址  |
| `10.1146` | Annual Reviews      | Annual Reviews 浏览器路线                        |
| `10.1073` | PNAS                | 匹配 PNAS 主刊 DOI 后使用 PNAS 备用路线          |
| `10.1037` | 美国心理学会（APA） | Zotero 常规全文查找                              |

前缀直接选择候选路线，无需请求 Crossref 判断出版社。`10.1016` 也用于非 Cell 期刊，
因此已知非 Cell 的 ISSN 不会走 Cell 官网；缺少本地期刊信息时先按 Cell 候选处理，
下载阶段再核验文章。未知前缀使用 Zotero 常规路线；页面 DOI 和域名仍需校验。

## 备用下载的触发与超时

对支持的 Nature 和 PNAS 主刊条目，常规获取提前失败或未找到 PDF 时立即启动
备用路线；常规获取开始后 8 秒仍未成功时，也启动备用路线。
8 秒等待发生在父条目确定后的全文阶段，不包含元数据查询时间。
Nature / PNAS 备用任务的预算为 30 秒。Cell 和 Science 在父条目完成后直接下载，
跳过通用 PDF 查找和 8 秒等待，浏览器任务预算为 60 秒。
Crossref 请求最多等待 5 秒；Cell 与 Annual Reviews 复用同一查询结果（缓存 5 分钟，最多 64 条）。
Annual Reviews 的 PDF 浏览器任务有 60 秒预算，包含共享 profile 排队及浏览器启动。
这些预算均不包含父条目元数据查询和附件入库时间，不能视为整个 API 请求的耗时上限。

## Nature 官网下载

插件直接调用系统 curl，不经过 shell，也不需要外部脚本：
Windows 使用系统目录中的 `curl.exe`，其他系统在 PATH 中查找 `curl`。
同一次任务使用独立的临时 Cookie 文件访问 DOI 对应的文章页和 PDF。

核对文章页 DOI 后，优先读取官网正文 PDF 下载按钮，没有按钮时才使用
`citation_pdf_url` 元数据。提前发布文章的正文链接可能以 `_reference.pdf` 结尾，
而元数据中的 `.pdf` 地址可能返回 HTML；插件使用网页提供的实际链接。
PDF 链接需要符合允许的 HTTPS 出版社域名，并校验下载文件的 PDF 文件头。

## PNAS 官网下载

PNAS 主刊（`10.1073/pnas.*`）通过已安装的 Google Chrome 下载。
插件使用独立 profile 和本地 CDP 连接，不需要 Node、Playwright 或额外下载浏览器。
Chrome 使用非零调试端口，保持有头模式并最小化窗口，不修改网页中的浏览器标记。

插件先核对官网元数据的 DOI 和 `citation_pdf_url`，再访问对应的 `/doi/pdf/`
下载地址，与 Cell 共用响应流下载函数：在响应头阶段拦截浏览器已认证的 PDF，
分块读取到流结束后校验 PDF 文件头，不依赖下载事件、PDF 查看器或保存对话框。
HTTP 访问错误直接返回诊断；网站验证响应继续交给浏览器处理，直到下载成功或预算到期。
不同条目共用一个专用 profile，任务串行运行；30 秒预算包含排队、Chrome 启动和下载。
PNAS Nexus 使用不同平台，本版本没有其出版社专用备用路线。

## Cell 系列官网下载

`10.1016` 先选 Cell Press 候选路线。插件从父条目的 ISSN、期刊名称 / 别名和
Cell 官网路径匹配随插件提供的期刊名录，覆盖 65 种期刊和 107 个 ISSN。
已知非 Cell 的 ISSN 回退常规路线；缺少可用本地信息时在下载阶段核验文章。

PII 从条目 URL 或 Crossref 的出版社链接中提取，构造 cell.com 正文和 PDF 地址，
不访问 Linking Hub 或 ScienceDirect 下载页面。匹配的元数据缺少 PII 时查询最多 5 秒，
失败会保留父条目并返回下载诊断。
同一任务复用 Crossref 查询结果；已经查询但未返回 PII 时不重复请求。

Cell 使用与 PNAS 共用的持久化专用 Chrome profile，任务串行执行。
浏览器保持有头模式，通过 CDP 显式最小化窗口和创建后台标签。
启动参数无法保证完全隐藏启动窗口；下载过程中不使用 PDF 查看器或保存对话框。
官网页面 DOI、期刊路径及 PII 通过校验后，直接读取浏览器已认证的 PDF 响应流，
收到流结束信号并校验 PDF 文件头后，再复用附件导入流程。
60 秒预算包含排队、PII 查询、浏览器启动和文件下载。

本轮实际验证的下载文章为 iScience 和 Neuron，其他期刊仍取决于页面兼容性和访问权限。

## Science 系列官网下载

对于 `10.1126` DOI，插件打开 Science 官网文章页，核对 `publication_doi`、
HTTPS 域名和文章路径，再通过共享 Chrome profile 和 CDP 响应流请求
`https://www.science.org/doi/pdf/{doi}?download=true`。浏览器任务预算为 60 秒，
包含排队、浏览器启动和下载。网站将无权限 PDF 重定向回文章页、返回非 PDF 内容
或拒绝访问时，任务返回诊断并保留父条目；网站验证可在预算内完成。
测试环境中六种 Science 期刊均有成功样本，但单篇文章仍受开放获取和机构权限限制。

## Annual Reviews API 元数据与网页 PDF 下载

网页 PDF 按钮的 `href="#"` 不是下载地址。插件读取按钮所在的 POST 表单，
在浏览器中提交 `/deliver/fulltext/<DOI>/<文章名>.pdf`，由网站跳转到带有效期的
`/docserver/fulltext/...pdf?expires=...&checksum=...` 地址。

插件与 PNAS、Cell 共用 `<Zotero 数据目录>/doi2pdf/chrome_profile`，串行使用有头、
最小化 Chrome。页面 DOI、表单方法及目标文章路径验证通过后，
在同一标签页提交实际表单，保留隐藏字段和浏览器认证状态；CDP 在 PDF 查看器接管前
读取原始响应流至 EOF，再校验 PDF 文件头并通过公共附件流程入库。
不持久化签名 URL，附件记录稳定的文章网页地址。

作者、期刊、ISSN、日期和摘要均来自 Crossref；API 未提供的卷期页码留空。
已有同 DOI 条目和可用 PDF 会被复用；`findFullText: false` 只创建或复用元数据，
显式 `pdfPath` 只跳过网页 PDF 下载，新父条目的元数据仍从 API 读取。
元数据核验失败时不创建占位条目；PDF 下载失败时保留已保存的父条目并返回诊断。

## 下载诊断

成功结果的 `fullText.source` 表示 PDF 来源：

| 来源            | 含义                    |
| --------------- | ----------------------- |
| `existing`      | 已有附件                |
| `native`        | Zotero 常规下载         |
| `nature`        | Nature 官网下载         |
| `pnas`          | PNAS 官网下载           |
| `cell`          | Cell 系列官网下载       |
| `annualreviews` | Annual Reviews 网页下载 |
| `science`       | Science 官网下载        |
| `local`         | 手动提供的本地 PDF      |

自动获取结果还包含 `attempts` 诊断。Nature、PNAS、Cell、Science 或 Annual Reviews 下载成功时，
`fullText.timings` 提供 `articleMs`、`pdfMs` 和 `totalMs`，单位为毫秒；
总时间包含启动、网页解析和文件校验；浏览器路线还包含排队，不包含附件入库。

下载异常时保留元数据，并通过 `fullText.message` 报告原因。
Nature、PNAS、Cell、Science 或 Annual Reviews 官网路线启动后，任务结束会在 Zotero 右下角显示 `doi2pdf` 提示：
绿色 `✔` 表示 PDF 已保存，红色 `❌` 表示失败，并显示文献名、DOI 和简短原因。
成功提示约 3 秒后关闭，失败提示约 5 秒后关闭；点击结果文字可打开 DOI 页面。
已有 PDF 或常规路线直接成功时，不额外显示备用路线提示。
系统缺少 curl、Chrome 启动失败或 profile 被占用，都可能导致备用下载失败。
浏览器路线常见错误码：

| 错误码                          | 含义                                   |
| ------------------------------- | -------------------------------------- |
| `CHROME_NOT_FOUND`              | 未找到已安装的 Google Chrome           |
| `NEEDS_BROWSER_ACCESS`          | 网站验证未在相应任务预算内完成         |
| `PNAS_TIMEOUT`                  | 其他 PNAS 备用任务超时                 |
| `PNAS_PDF_UNAVAILABLE`          | PNAS 返回 PDF 访问错误状态             |
| `CELL_TIMEOUT`                  | Cell 浏览器任务超时                    |
| `PII_NOT_FOUND`                 | 已识别 Cell，但没有文章 PII            |
| `JOURNAL_MISMATCH`              | 期刊证据不一致                         |
| `PII_MISMATCH`                  | 出版社提供的文章标识不一致             |
| `CELL_PDF_UNAVAILABLE`          | Cell 返回 PDF 访问错误状态             |
| `SCIENCE_TIMEOUT`               | Science 浏览器任务超时                 |
| `SCIENCE_PDF_UNAVAILABLE`       | Science PDF 被拒绝、重定向或返回非 PDF |
| `ANNUALREVIEWS_TIMEOUT`         | Annual Reviews PDF 浏览器任务超时      |
| `ANNUALREVIEWS_PDF_UNAVAILABLE` | 缺少 PDF 表单或网站拒绝 PDF 访问       |

浏览器下载仍受网站验证和访问权限限制。超时会终止本次任务启动的 curl 或 Chrome 子进程。

## 运行数据与清理

运行数据目录从 `Zotero.DataDirectory.dir` 读取，即 Zotero 设置中的数据目录。
构建产物和 XPI 不包含开发机器的数据路径：

```text
<Zotero 数据目录>/doi2pdf/
  chrome_profile/       Chrome 配置、Cookie 和缓存，跨任务与插件升级保留
  downloads/            各任务的独立暂存目录，完成或失败后清理
```

常规下载、Nature curl、PNAS 和 Cell Chrome 都在 `downloads` 下使用独立的
`doi2pdf-*` 目录。任务只清理自己的暂存文件和临时 Cookie，不删除文献数据库、
已有附件或 Chrome profile；profile 中的会话保留。

修改 Zotero 数据目录并重启后，新任务使用新路径，旧目录不自动迁移或删除。
插件设置由 Zotero 的偏好设置系统管理，Chrome 配置保存在上述 profile 中。
