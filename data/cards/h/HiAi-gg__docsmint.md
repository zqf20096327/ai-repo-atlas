# HiAi-gg/docsmint

⭐ 72 · TypeScript · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/HiAi-gg/docsmint) · [官网](https://docsmint.com) · 个人维护

**自托管知识库：人类与 AI agent 经 MCP 共用同一批文档**

DocsMint 是一个可自托管或使用托管云的文档知识库：支持富文本/Markdown 编辑、文件夹-分类-标签组织，检索结合关键词、语义、容错与图关系（GraphRAG），文档变更后台自动刷新索引。AI agent 可通过 MCP（托管 HTTP 或自托管 stdio/HTTP 桥）、REST、TypeScript SDK 与 CLI 搜索、读取、更新同一知识，凭据支持全局或分类级 read/edit/write 作用域。自托管需 Docker Compose，含 PostgreSQL、Redis、SeaweedFS；嵌入式模型可用 OpenRouter API key 或本地 Ollama。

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

- MCP 接入含 24 个工具、2 个 prompt、3 个 resource，支持批处理与工作区检查
- 混合检索结合关键词、语义、跨语言与图关系，索引随编辑后台自动刷新
- 分类级凭据提供显式 read/edit/write 权限控制
- 提供 Docker 自托管与 DocsMint Cloud 两种运行方式

## 适用场景

- 用 Docker 在自己服务器上搭建个人/团队知识库
- 让编码 agent 或 MCP 客户端搜索和维护同一份文档库
- 跨语言、含错别字的文档检索场景

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **Turn your documents into knowledge you and your AI agents can use.**
> L5: Write and organize notes, guides, and project documentation in one workspace.
> L64: **Self-hosted alternative:** run DocsMint with Docker, create an API

## 星数曲线

```mermaid
xychart-beta
    title "HiAi-gg/docsmint 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-20", "2026-11-29"]
    y-axis "stars" 69 --> 113
    line [109, 110, 109, 74, 75, 72, 72]
```

2026-10-27 109 → 2026-11-29 72（-37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3b45c6a38efd` · [字段定义](../../DATASET.md)*
