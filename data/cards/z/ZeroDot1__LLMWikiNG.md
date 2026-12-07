# ZeroDot1/LLMWikiNG

⭐ 44 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/ZeroDot1/LLMWikiNG) · 个人维护

**本地隐私 wiki 平台：用本地 LLM 把资料编译成互联知识库**

基于 Karpathy LLM Wiki 模式与 OKF v0.3 格式的本地知识库系统：将原始文档一次性编译为交叉链接的 Markdown wiki，而非每次查询用 RAG 重新生成；LLM 在 ingest 时生成摘要、更新页面、记录矛盾。提供 wiki.sh CLI（init/ingest/search/lint/sync/export 等）与 FastAPI WebUI，含知识图谱、BM25/FTS5 搜索、标签云、版本历史、审计日志、MCP/API 密钥管理与 Tailscale 集成。面向个人知识管理用户，运行需配置本地 LLM 后端（Ollama）。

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

- 三层结构：raw 原始文档、LLM 维护的互联 wiki、CLI/配置工作流
- CLI 覆盖 init/ingest/search/lint/sync/export/history/reset 等完整命令
- WebUI 含 2D 知识图谱、WYSIWYG 编辑器、BM25 与 tag 语法搜索
- 提供 REST API、MCP 写路径与 API-Key/用户权限管理

## 适用场景

- 把文章、PDF、笔记长期编译成结构化个人知识库
- 本地离线环境下浏览、搜索和维护 wiki 内容
- 通过 API/MCP 让 agent 远程读写自己的 wiki

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L9: A complete pattern for building and maintaining a personal knowledge base (wiki) using the standardized Open Knowled
> L19: Instead of searching documents ad-hoc via RAG (Retrieval-Augmented Generation) on every query and regenerating know
> L34: * `./wiki.sh ingest ` – Reads a new source, archives it in `raw/`, generates an AI summary, creates/updates the wik

## 星数曲线

```mermaid
xychart-beta
    title "ZeroDot1/LLMWikiNG 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-07 44 → 2026-12-07 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `dfbec9e35e2a` · [字段定义](../../DATASET.md)*
