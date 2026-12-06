# ZeroDot1/LLMWikiNG

⭐ 44 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/ZeroDot1/LLMWikiNG) · 个人维护

**本地 LLM 维护的个人知识库 wiki 平台，浏览器读取管理**

基于 Karpathy LLM Wiki Pattern 与 Open Knowledge Format (OKF) v0.2 的本地知识库系统：将原始文档一次性编译为结构化、互链的 Markdown wiki，由本地 LLM agent 摄入新来源、生成摘要、更新页面并记录矛盾。提供 wiki.sh CLI（init/ingest/search/lint/sync/export 等）与 FastAPI WebUI，含 BM25 全文检索、知识图谱可视化、版本历史、SMTP 周报、MCP/API-Key 管理、Tailscale 集成与服务器备份。本地运行、无广告，PDF 导出依赖可选的 weasyprint。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 OKF v0.2 将原始文档编译为互链 Markdown wiki，LLM 持续更新并记录矛盾
- CLI（wiki.sh）与 WebUI 双入口：ingest、FTS5/BM25 搜索、lint 健康检查、自更新
- 无外部依赖的 Canvas 知识图谱，支持 1,000+ 页面的懒加载与物理布局
- WebUI 集成用户管理、M-Key/Per-User MCP-Key、Tailscale/Funnel 与服务端备份

## 适用场景

- 用本地 LLM 把零散 PDF/文章沉淀为长期维护的个人知识库
- 在浏览器中检索、编辑、导出多 wiki 内容并查看知识图谱
- 通过 API/MCP 让远程 agent 访问本地 wiki 数据

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L9: A complete pattern for building and maintaining a personal knowledge base (wiki) following the standardized Open Kno
> L19: Instead of searching documents ad-hoc via RAG (Retrieval-Augmented Generation) on every query and regenerating know
> L34: * `./wiki.sh ingest ` – Reads a new source, archives it in `raw/`, generates an AI summary, creates/updates the wik

## 星数曲线

```mermaid
xychart-beta
    title "ZeroDot1/LLMWikiNG 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-06 44 → 2026-12-06 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `239d23232f0c` · [字段定义](../../DATASET.md)*
