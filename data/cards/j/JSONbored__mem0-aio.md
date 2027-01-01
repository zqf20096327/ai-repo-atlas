# JSONbored/mem0-aio

⭐ 22 · Python · 推送 2026-12-21 · [GitHub](https://github.com/JSONbored/mem0-aio) · [官网](https://aethereal.dev) · 个人维护

**为 homelab 用户提供 Mem0 OpenMemory 单容器自托管部署**

将 Mem0 OpenMemory 打包为单一 Docker 镜像：用 s6-overlay 捆绑 Qdrant 向量库、FastAPI/MCP 服务器与 Next.js 仪表盘，附 Unraid CA 模板实现开箱即用。面向 homelab 用户，主打本地自托管记忆层。上游已退役 OpenMemory，该仓库固定最后源码版本并独立钉住 Python SDK。默认绑定内置 SQLite+Qdrant，可切换外部向量库与多家模型提供方；MCP/API 端口默认仅容器内可访问，对外发布需显式配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单容器捆绑 Qdrant + OpenMemory API/MCP + Web UI，附 Unraid CA 模板
- MCP 专用端口支持 Streamable HTTP 与 SSE 接入客户端
- 可切换 Ollama/Anthropic/DeepSeek 等提供方及 Chroma/pgvector/Milvus 等外部向量库
- 内置 Qdrant 多版本迁移启动机制与备份脚本

## 适用场景

- 在 Unraid 上自托管本地 AI 记忆层
- 为 Claude 等 MCP 客户端提供长期记忆服务
- 需要本地数据不出门的隐私场景部署

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: An Unraid-first, single-container deployment of Mem0 OpenMemory for people who want the easiest reliable self-hosted
> L7: `mem0-aio` keeps the critical first-boot dependency bundled: Qdrant plus persistent local storage. The wrapper is op

## 星数曲线

```mermaid
xychart-beta
    title "JSONbored/mem0-aio 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-12-03 21 → 2027-01-01 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1604e78d87ee` · [字段定义](../../DATASET.md)*
