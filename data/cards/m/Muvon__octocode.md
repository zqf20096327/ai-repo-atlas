# Muvon/octocode

⭐ 539 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Muvon/octocode) · [官网](https://octomind.run/product/octocode) · 组织维护

**面向 AI 助手的代码库语义搜索与依赖图 MCP 服务器**

用 Rust 编写的 CLI 与 MCP 服务器，为代码库提供语义搜索、结构化搜索与符号/依赖关系图。默认使用本地 FastEmbed 嵌入与重排模型，无需 API key；通过 Tree-sitter 从当前源码提取符号关系，无需索引即可工作。可接入 Claude Code、Codex、Cursor、Windsurf 等 MCP 客户端，也可直接在终端使用。支持 15 类语言，可选启用 LSP 工具与 GraphRAG，索引存储在仓库外的本地数据目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合向量+关键词搜索，默认本地模型运行，无需 API key
- Tree-sitter 实时符号/依赖图，结构搜索与签名查看不需索引
- 内置 MCP 服务器，支持 Claude Code/Codex/Cursor/Windsurf 等客户端
- 可选 LSP 集成与 GraphRAG 文件语义搜索

## 适用场景

- 让 AI 助手按意图查找代码而不仅是关键词匹配
- 追踪文件与符号之间的调用、继承、导入关系
- 在终端直接对代码库做语义搜索
- 为 agent 提供签名级代码阅读以减少上下文占用

## 场景标签

`语义搜索` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L20: Octocode is a Rust CLI and MCP server for exploring codebases. It combines semantic search, structural search, and 
> L83: ## MCP integration
> L176: Current source → Language parsers → Live file and symbol graph → MCP tools

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octocode 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 530 --> 540
    line [531, 532, 531, 532, 534, 535, 536, 538, 539, 539]
```

2026-12-04 531 → 2027-01-02 539（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `47e1ad102e43` · [字段定义](../../DATASET.md)*
