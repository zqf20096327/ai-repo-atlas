# HiAi-gg/docsmint

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/HiAi-gg/docsmint) · [官网](https://docsmint.com) · 组织维护

**给个人与 AI agent 用的自托管知识库：写作、混合检索、GraphRAG、MCP**

DocsMint 是一个文档/知识管理工作区：提供富文本与 Markdown 编辑、按文件夹/分类/标签组织文档，检索层组合关键词、语义、容错与图关系实现跨语言混合搜索，文档编辑后台自动刷新索引。对外通过 MCP、REST、TypeScript SDK 和 CLI 暴露搜索、读取与更新能力，自托管 stdio 桥接提供 24 个工具、2 个 prompts、3 个 resources，类别密钥可授予 read/edit/write 级别的访问范围。部署方式为 Docker 快速启动（内置 PostgreSQL、Redis、SeaweedFS），或使用托管版 DocsMint Cloud；嵌入/生成支持 OpenRouter 或本地 Ollama。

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

- 混合搜索：关键词+语义+容错+图关系，跨语言检索
- MCP 接入：托管 Streamable HTTP 与自托管 stdio 桥（24 工具）及 HTTP /mcp 端点
- 类别作用域密钥控制 read/edit/write 权限
- Docker 一键启动，本地可用 Ollama（bge-m3、qwen3:8b）

## 适用场景

- 把个人笔记和项目文档整理成可被 AI agent 检索的知识库
- 团队自托管文档站并通过 MCP/REST 接入自有工具链
- 在无外网云端依赖的环境下用本地模型做文档嵌入与检索

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **Turn your documents into knowledge you and your AI agents can use.**
> L80: - **Keep agents close to the source.** Let your tools search, read, and update
> L157: - Docker Engine or Docker Desktop
> L160:  - an OpenRouter API key; or

## 星数曲线

```mermaid
xychart-beta
    title "HiAi-gg/docsmint 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-12", "2026-12-20", "2026-12-23", "2026-12-28"]
    y-axis "stars" 71 --> 74
    line [72, 73, 72, 73, 73]
```

2026-11-29 72 → 2026-12-28 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9464e84f7381` · [字段定义](../../DATASET.md)*
