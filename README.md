# doi2pdf

[![zotero target version](https://img.shields.io/badge/Zotero-9%20%7C%2010.0.x%20%7C%2011.0.x-green?style=flat-square&logo=zotero&logoColor=CC2936)](https://www.zotero.org)
[![License: AGPL-3.0-or-later](https://img.shields.io/github/license/CarhoJohn/doi2pdf)](LICENSE)

**把 DOI 变成 Zotero 中的文献条目和 PDF 附件。**

doi2pdf 通过 Zotero 本地 API
接收 DOI，获取文献信息、下载 PDF，并保存到指定收藏夹（Collection），方便与Agent、脚本、文献管理工具等集成。

## 目录

- [主要功能](#主要功能)
- [安装](#安装)
- [快速使用](#快速使用)
- [API 参考](#api-参考)
- [开发](#开发)
- [项目来源与许可证](#项目来源与许可证)
- [原理与实现细节](doc/implementation.md)

## 主要功能

- **当前支持出版社专用下载**：Nature / Springer Nature、Cell Press、Science、Annual Reviews，以及 PNAS 主刊。Cell Press 使用期刊信息进一步确认；PNAS Nexus 不在支持范围内。APA DOI 前缀目前使用 Zotero 常规全文查找。
- **自动下载 PDF**：添加 DOI 时默认查找全文，并保存为 Zotero 附件；也可以为已有条目补充 PDF。
- **按 DOI 选择下载路线**：随插件提供出版社前缀先验；Nature 和 PNAS 主刊支持官网备用下载，Science 与已识别的 Cell 系列使用官网浏览器下载。
- **Annual Reviews API 导入与网页下载**：通过 DOI 前缀选择 Annual Reviews，按完整 DOI 查询 Crossref 获取题录；通过 Chrome 提交 PDF 下载表单。
- **减少重复导入**：按 DOI 复用已有条目，已有可访问的 PDF 时直接复用附件。
- **指定保存位置**：在插件设置中选择默认收藏夹，支持 `父级/子级` 路径；也可在请求中指定收藏夹。
- **导入本地 PDF**：将本机已有文件复制为附件，保留原文件。

简单来说，插件先通过 Zotero 获取文献信息，再尝试下载全文；找不到 PDF 时仍保留
文献条目。下载依赖当前网络的开放获取或机构访问权限。

PNAS、Cell、Science 和 Annual Reviews 官网下载需要已安装 Google Chrome。浏览器使用最小化的专用窗口，启动瞬间仍可能短暂显示。

## 快速使用

### 1. 安装插件

1. 从 [GitHub Releases](https://github.com/CarhoJohn/doi2pdf/releases) 下载 `.xpi` 文件。
2. 在 Zotero 中打开 `工具 > 插件`，点击齿轮图标，选择 `从文件安装插件...`。

### 2. 启用本地 API 并设置收藏夹

- 启用 Zotero 本地 API：在 `设置 > 高级` 中打开API，一般是 `http://localhost:23119`
- 在 Zotero 设置的 doi2pdf 页面填写目标收藏夹，默认是 `doi2pdf`。
  填写 `父级/子级` 可保存到嵌套收藏夹；不存在的收藏夹会在首次使用时创建。
- Chrome 可执行文件路径默认留空，插件会自动查找。Windows 先检查注册表中的
  `App Paths\chrome.exe`，再检查 Program Files、Program Files (x86) 和当前用户
  LocalAppData 下的 `Google\Chrome\Application\chrome.exe`。
  自定义安装或便携版可填写 `chrome.exe` 的完整路径，PNAS 和 Cell 共用此设置。
  填写的路径无效时返回 `CHROME_NOT_FOUND`；清空即可恢复自动查找，下次下载时生效。

### 3. 添加 DOI 并下载 PDF

先完成下方的[接口授权](#接口授权)，再用脚本或 API 工具发送请求。
首次获取写入授权时，Zotero 会弹窗提示，请按提示选择允许方式。
只需提供 DOI，插件就会尝试下载 PDF：

```http
POST http://localhost:23119/api/plus/add-doi
Content-Type: application/json
Zotero-Server-ID: <健康检查响应头中的值>
Zotero-API-Key: <授权获得的 key>

{
  "doi": "10.1038/s41562-026-02563-9"
}
```

条目会保存到插件设置的收藏夹；传入 `collectionKey` 可指定其他收藏夹。
只想获取文献信息时，增加 `"findFullText": false`。

### 3. 查看下载结果

响应中的 `itemKey` 是文献条目的标识，`fullText.status` 表示 PDF 结果：

| 值          | 含义                                      |
| ----------- | ----------------------------------------- |
| `found`     | PDF 已可用，响应包含附件 ID 和 key        |
| `not_found` | 未找到 PDF，文献条目已保留                |
| `failed`    | 下载或导入失败，原因见 `fullText.message` |
| `skipped`   | 请求关闭了全文查找，且未提供本地 PDF      |

外层 `status: "success"` 表示文献条目处理成功，PDF 是否成功请看 `fullText`。
需要补充全文或导入本地文件时，见下方 [API 参考](#api-参考)。

## API 参考

所有接口均以 `http://localhost:23119` 为基础地址。POST 请求使用 JSON，
并携带当前 Zotero 要求的认证头。

| 方法 | 路径                            | 用途                   |
| ---- | ------------------------------- | ---------------------- |
| POST | `/api/plus/add-doi`             | 添加 DOI 并获取 PDF    |
| POST | `/api/plus/find-fulltext`       | 为已有条目查找 PDF     |
| POST | `/api/plus/import-pdf`          | 向已有条目导入本地 PDF |
| GET  | `/api/plus`                     | 检查插件是否运行       |
| GET  | `/api/plus/selected-collection` | 获取当前选中的收藏夹   |

### 接口授权

**POST 接口继承 Zotero 本地 API 的写入认证要求。** 在实测的 Zotero 10.0.5 中，
首次没有授权 key 时，调用方需要先请求 Zotero 的
`POST /api/local/authorize` 获取写入授权。操作流程如下：

1. **准备就绪**：启动 Zotero，确认本地 API 已启用且 doi2pdf 插件已安装。
2. **识别当前 Zotero**：调用方先 GET `/api/plus`，读取响应头中的
   `Zotero-Server-ID`，用于后续写入请求。
3. **首次请求授权**：没有可用 key 时，调用方向 `POST /api/local/authorize`
   提交应用名称（`appName`），Zotero 会弹出写入授权提示。
4. **在 Zotero 中确认**：核对弹窗中的应用名称，选择“允许”或“始终允许”。“允许”对应一次写入；“始终允许”获得的 key 可以用于后续请求。选择拒绝则不会获得写入授权。

### 添加 DOI 并获取 PDF

`POST /api/plus/add-doi`

```json
{
  "doi": "10.1038/s41562-026-02563-9",
  "collectionKey": "doi2pdf",
  "findFullText": true,
  "shortTitle": "Custom short title"
}
```

| 字段            | 必填 | 说明                                                                                                                                                         |
| --------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `doi`           | 是   | DOI 或可解析的 DOI URL                                                                                                                                       |
| `collectionKey` | 否   | 目标收藏夹的 key；省略时使用插件设置                                                                                                                         |
| `findFullText`  | 否   | 是否查找全文，默认 `true`                                                                                                                                    |
| `shortTitle`    | 否   | 非空字符串会覆盖 Short Title；省略或空字符串不改动                                                                                                           |
| `methods`       | 否   | Zotero 常规全文解析方法的字符串数组；省略或空数组时使用默认顺序                                                                                              |
| `pdfPath`       | 否   | 本机可读的 PDF 绝对路径；提供时文件会复制到 Zotero 附件存储，跳过网络查找，原文件保留。文件校验失败时返回错误。手动提供文件时，请确保 PDF 内容对应所填 DOI。 |

响应示例（省略条目摘要等字段）：

```json
{
  "status": "success",
  "itemID": 123,
  "itemKey": "ABC12345",
  "created": true,
  "fullText": {
    "status": "found",
    "source": "nature",
    "attachmentID": 456,
    "attachmentKey": "XYZ12345"
  }
}
```

`created` 表示是否新建文献条目；完整下载状态见[查看下载结果](#3-查看下载结果)。

### 为已有条目查找 PDF (待优化)

`POST /api/plus/find-fulltext`

```json
{
  "itemKey": "ABC12345",
  "methods": ["doi", "url", "oa", "custom"]
}
```

`itemKey` 必填，指向用户库中的文献条目；`methods` 可选，省略或空数组时使用
Zotero 默认全文解析顺序。响应包含 `item` 和 `fullText`。
Nature 和 PNAS 主刊也会尝试出版社备用下载；Cell、Science 和 Annual Reviews 路线直接使用浏览器下载。
`methods` 仅控制常规解析器，对直接使用浏览器的路线无效。

### 向已有条目导入本地 PDF

`POST /api/plus/import-pdf`

```json
{
  "itemKey": "ABC12345",
  "expectedDOI": "10.1038/s41562-026-02563-9",
  "pdfPath": "E:/Downloads/s41562-026-02563-9_reference.pdf"
}
```

三个字段均必填。接口只查找用户库中的指定条目，不创建新条目，也不改动父条目的
元数据或收藏夹。已有可访问的 PDF 时返回已有附件。

| 错误码           | 含义                                 |
| ---------------- | ------------------------------------ |
| `ITEM_NOT_FOUND` | 条目不存在、已删除或不是文献条目     |
| `DOI_MISMATCH`   | 父条目的 DOI 与 `expectedDOI` 不匹配 |
| `INVALID_PDF`    | 路径或 PDF 文件无效                  |

成功响应包含 `itemID`、`itemKey`，以及带附件 ID/key 的 `fullText`。

### 其他接口

- **健康检查**：GET `/api/plus`，返回 `Zotero Local API Plus is running.`。
- **当前收藏夹**：GET `/api/plus/selected-collection`，
  返回 `{"name": "我的集合", "key": "ABC12345"}`；
  未选中时返回 `No Collection selected.`。

---

## 开发

项目结构见 [structure.md](structure.md)。文献创建流程、出版社下载策略和故障诊断见[原理与实现细节](doc/implementation.md)。

开发环境需要 Node.js 18+ 和 npm。

```bash
npm install
npm run start
```

热重载开发建议使用单独的 Zotero profile。构建安装包：

```bash
npm run build
```

XPI 位于 `.scaffold/build/doi2pdf-v<version>.xpi`；版本也可从 `.scaffold/build/addon/manifest.json` 确认。
按上面的[安装步骤](#安装)安装 XPI，安装前关闭正在运行的开发实例或旧的开发安装。

依赖通过 npm 别名隔离：`@typescript/native` 提供 TypeScript 7 的 `tsc`，
`typescript` 指向 `@typescript/typescript6`，为 ESLint 提供兼容的编译器 API。
不要将这两个别名直接替换为单一的 TypeScript 7 依赖。

PDF 流程的单元测试使用 Node.js 内置测试运行器和内存中的 Zotero、文件、网络替身，
不访问真实文献库，不需要启动 Zotero 或 Chrome：

```bash
npm ci
npm run test:unit
```

CI 会独立运行这组测试。Git 仅收录 `test/pdf.unit.test.mjs`；`test/` 下的浏览器
profile、Cookie、PDF、日志和实测产物继续忽略。增加测试文件时应在 `.gitignore`
中逐个开放，避免将本地运行数据提交到仓库。测试文件不会打包进 XPI。

## 项目来源与许可证

本项目基于 [GOKORURI007/zotero-api-plus](https://github.com/GOKORURI007/zotero-api-plus)
的 `v0.2.1` 继续开发，使用 [AGPL-3.0-or-later](LICENSE) 许可证。
欢迎通过 Issue 和 Pull Request 反馈问题或贡献改进。
