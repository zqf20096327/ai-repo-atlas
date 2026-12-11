# ogkai11/selene-retrieval

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/ogkai11/selene-retrieval) · 个人维护

**让本地 AI 应用隐私搜索本机文件的 Windows 桌面应用与 MCP 服务器**

Windows 桌面应用与 MCP 服务器，索引本机文件夹并供 Claude Desktop、Cursor、VS Code 等 MCP 应用检索。核心是混合搜索（向量索引+关键词），自带小型嵌入模型，无需账户与 API key，文件更新由文件夹监视器自动同步。提供 Search/Ask（带编号引用的答案）、Prompt Enhancer 与 Activity 审计页。可选接入在线 AI provider（Claude/DeepSeek/OpenRouter/Ollama/vLLM 等）。限制：当前为 beta、未签名安装包，发行版仅限 Windows 10/11 x64，macOS 版需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合搜索：向量索引+关键词，检索结果含文件路径与行范围
- 内置嵌入模型，无需账户与 API key，本地运行
- MCP 服务器支持一键连接 Claude Desktop、Cursor、VS Code
- 读取 PDF/Office/Markdown/代码等多格式，隐私沙盒与密钥存储

## 适用场景

- 让 Claude Desktop 或 Cursor 检索本机文档与代码
- 在本地离线索引私人文件夹并做语义搜索
- 为粗糙提示词补充本机文件上下文

## 场景标签

`RAG` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: Selene Retrieval is a Windows desktop app and MCP server. It indexes folders on your PC and lets Claude Desktop, Cur
> L9: MCP server
> L35: - Finds passages by meaning and by exact words (hybrid search: a vector index plus keyword search).

## 星数曲线

```mermaid
xychart-beta
    title "ogkai11/selene-retrieval 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e1f85eae618b` · [字段定义](../../DATASET.md)*
