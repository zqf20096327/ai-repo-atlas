# HiAi-gg/docsmint

⭐ 72 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/HiAi-gg/docsmint) · [官网](https://docsmint.com) · 组织维护

**供人与 AI agent 共用的自托管知识库，含混合检索与 MCP 接入**

DocsMint 是一个知识库/文档工作区：支持富文本与 Markdown 编辑，按文件夹、分类、标签组织文档；检索结合关键词、语义、容错与图关系（GraphRAG、跨语言）。文档通过 MCP、REST、SDK 和 CLI 暴露给 agent，自托管 stdio 桥接提供 24 个工具；凭据支持全局键与分类级 read/edit/write 权限。可自托管（Apache-2.0，Docker 部署，含 PostgreSQL/Redis/SeaweedFS），或使用托管的 DocsMint Cloud（免费档含每月 200 次 MCP 调用限额）。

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

- 混合检索：关键词、语义、容错与图关系，支持跨语言
- 通过 MCP/REST/SDK/CLI 向 agent 暴露 24 个工具、2 个 prompts、3 个 resources
- 分类级凭据提供明确的 read/edit/write 权限控制
- 文档编辑后台自动刷新检索索引

## 适用场景

- 把项目文档和笔记集中到一个可检索的工作区
- 让编码/研究 agent 通过 MCP 搜索和更新同一份知识库
- 自托管部署并配置本地 Ollama 模型做嵌入与检索
- 按分类为不同集成分配最小权限的 API 凭据

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **Turn your documents into knowledge you and your AI agents can use.**
> L76: - **Keep knowledge easy to edit.** Use a rich visual editor or Markdown;
> L80: - **Keep agents close to the source.** Let your tools search, read, and update

## 星数曲线

```mermaid
xychart-beta
    title "HiAi-gg/docsmint 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-20", "2026-12-07"]
    y-axis "stars" 69 --> 112
    line [109, 74, 75, 72, 72]
```

2026-11-07 109 → 2026-12-07 72（-37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `b6af6717c317` · [字段定义](../../DATASET.md)*
