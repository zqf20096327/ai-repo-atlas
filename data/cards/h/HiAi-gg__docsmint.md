# HiAi-gg/docsmint

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/HiAi-gg/docsmint) · [官网](https://docsmint.com) · 组织维护

**面向个人与 AI agent 的自托管知识库：混合搜索、GraphRAG 与 MCP 接入**

DocsMint 是一个可自托管的知识库/文档工作区：用富文本或 Markdown 编辑整理文档，后台对文档做分块与嵌入，搜索结合关键词、语义、容错与图关系并支持跨语言。通过 MCP（托管 Streamable HTTP、自托管 stdio bridge、自托管 HTTP 三条路径）、REST、TypeScript SDK 与 CLI 让 agent 搜索/读取/更新同一知识，自托管 bridge 提供 24 个工具、2 个 prompt、3 个资源，支持全局或类别级作用域凭证。可用 Docker 快速启动（PostgreSQL/Redis/SeaweedFS），也可使用托管版 DocsMint Cloud（免费档每月 200 次 MCP 调用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 搜索组合关键词、语义、拼写容错与图关系，支持跨语言
- 通过 MCP/REST/SDK/CLI 让 agent 访问同一知识库
- 自托管 MCP bridge 提供 24 个工具与类别级权限凭证
- 文档编辑后后台自动刷新搜索索引

## 适用场景

- 自托管一个供个人和 AI agent 共用的文档知识库
- 给编码 agent 配置 MCP 通道来搜索和维护项目文档
- 用 Docker 快速搭建含 PostgreSQL/Redis/存储的完整知识库栈

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L36: ## Connect your AI agent
> L64: **Self-hosted alternative:** run DocsMint with Docker, create an API
> L78: - **Find the document you mean.** Search combines keywords, meaning, typo

## 星数曲线

```mermaid
xychart-beta
    title "HiAi-gg/docsmint 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-12", "2026-12-20", "2026-12-23", "2026-12-27"]
    y-axis "stars" 71 --> 74
    line [72, 73, 72, 73, 73]
```

2026-11-28 72 → 2026-12-27 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f153348c4a5c` · [字段定义](../../DATASET.md)*
