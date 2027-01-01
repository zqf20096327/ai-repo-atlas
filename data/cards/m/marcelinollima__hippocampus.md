# marcelinollima/hippocampus

⭐ 10 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/marcelinollima/hippocampus) · 个人维护

**自托管的 MCP 长期记忆服务器：跨会话与机器共享一份记忆**

以 MCP 服务器形式自托管的长期记忆系统：记忆存为纯 Markdown 文件，SQLite 做索引，用 BM25（FTS5）+ 本地 ONNX 向量嵌入（384 维，按小节切分）+ 手写 [[链接]] 知识图三路信号做混合检索，经 RRF 融合。为 Claude Code 注册自动召回与整理 hooks，每条记忆带 active/pending/resolved/superseded 状态；提供 constellation 风格 web UI、REST/MCP 工具与 CLI。嵌入本地运行无需 API key；可本机或小 VPS（1GB RAM）部署，Docker 与 systemd 方式均有给出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- BM25 + 本地向量 + 知识图三路混合检索（RRF 融合）
- 记忆为纯 Markdown，索引可随时删除重建（hippocampus sync --full）
- Claude Code hooks：每条 prompt 自动召回、会话结束自动整理
- 本地 ONNX 嵌入，无需 API key，支持 50+ 语言

## 适用场景

- 让 Claude Code 在多个项目文件夹与多台机器间共享同一份记忆
- 记录运维事实（服务器、数据库、修复历史）供 agent 自动召回
- 跟踪跨会话未完成事项（list_pending）并自动整理 resolved

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Hippocampus is an **MCP memory server** you run yourself. It stores memories
> L17: as plain Markdown files, indexes them in SQLite, and finds them with **hybrid
> L187: The server speaks MCP over streamable HTTP, so any MCP client that supports it

## 星数曲线

```mermaid
xychart-beta
    title "marcelinollima/hippocampus 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-10", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 11
    line [3, 7, 8, 10, 10]
```

2026-10-28 3 → 2027-01-01 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2839cf5fd976` · [字段定义](../../DATASET.md)*
