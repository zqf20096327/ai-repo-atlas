# HiAi-gg/docsmint

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/HiAi-gg/docsmint) · [官网](https://docsmint.com) · 组织维护

**给个人与 AI agent 用的自托管知识库：富文本、混合搜索与 MCP 接入**

DocsMint 是一个可自托管的知识库/文档工作台：用富文本编辑器或 Markdown 组织文档（文件夹/分类/标签），搜索组合关键词、语义、容错与图关系（混合搜索 + GraphRAG），文档变更后台自动刷新索引。通过 MCP（stdio 桥接或 HTTP，24 个工具）、REST、TypeScript SDK 与 CLI 让 agent 搜索、读取和更新同一知识源，支持按分类的 read/edit/write 权限密钥。依赖 Docker Compose 运行 PostgreSQL、Redis、SeaweedFS；嵌入/生成需 OpenRouter key 或本地 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管 stdio 桥暴露 24 个 MCP 工具、2 个 prompt、3 个资源，含批量操作
- 混合搜索：关键词 + 语义 + 容错 + 跨语言图关系，编辑后台刷新索引
- 分类级 read/edit/write 权限密钥，限制集成可访问范围
- 一个 npm 包同时提供 TypeScript SDK、CLI 与 docsmint-mcp 桥接

## 适用场景

- 自托管一个供我和 AI agent 共用的文档知识库
- 用 Ollama 本地模型跑嵌入，离线环境管理知识
- 通过 MCP 让 coding agent 搜索和更新项目文档
- 按分类密钥给外部集成只读/可编辑的受限访问

## 场景标签

`知识库管理` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **Turn your documents into knowledge you and your AI agents can use.**
> L76: - **Keep knowledge easy to edit.** Use a rich visual editor or Markdown;
> L80: - **Keep agents close to the source.** Let your tools search, read, and update

## 星数曲线

```mermaid
xychart-beta
    title "HiAi-gg/docsmint 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-20", "2026-12-23", "2026-12-26"]
    y-axis "stars" 71 --> 74
    line [72, 73, 72, 73, 73]
```

2026-11-27 72 → 2026-12-26 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3692eba9048b` · [字段定义](../../DATASET.md)*
