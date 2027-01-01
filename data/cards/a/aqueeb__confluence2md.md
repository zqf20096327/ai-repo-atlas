# aqueeb/confluence2md

⭐ 49 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/aqueeb/confluence2md) · 个人维护

**给 Confluence 文档维护者：把 .doc 导出转成干净 Markdown**

用 Go 编写的 CLI 工具，将 Confluence「导出为 Word」生成的 MIME 编码 HTML 文件（伪装成 .doc）解析并转换为 Markdown。内部调用 pandoc 做 HTML 转 Markdown，再清理 Confluence 特有产物（信息框转 blockquote、emoji 图片转 Unicode、移除包裹 div 等）。支持单文件、整目录批量转换，也可通过页面 URL 与只读 token 直接从 Confluence 拉取单页或整棵页面树。Release 二进制内嵌 pandoc、零外部依赖；源码编译需本机安装 pandoc。不支持真正的二进制 .doc/.docx 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 pandoc 的零依赖发布二进制
- 输出面向分块与嵌入优化的干净 Markdown
- 凭 URL 和只读 token 拉取单页或整棵页面树并镜像目录结构
- 批量转换目录，失败页面警告后继续并在退出时报错

## 适用场景

- 把 Confluence 内容迁移到 GitBook/Docusaurus/MkDocs 等静态站点
- 为 LangChain/LlamaIndex 等流水线准备 Confluence 知识库
- 给 Copilot/Cursor 等 AI 编码助手提供团队文档上下文
- 生成不依赖 Confluence 或 Word 即可阅读的文档备份

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L11: A CLI tool to convert Confluence MIME-encoded `.doc` exports to clean Markdown.
> L23: You can't convert Confluence exports to Markdown for version control, static site generators, or LLM/RAG pipelines—

## 星数曲线

```mermaid
xychart-beta
    title "aqueeb/confluence2md 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-12-03 49 → 2027-01-01 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f89b9c64b38f` · [字段定义](../../DATASET.md)*
