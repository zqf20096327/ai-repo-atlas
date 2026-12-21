# chedim/babyseat

⭐ 22 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/chedim/babyseat) · 个人维护

**模型可编程图记忆的本地聊天座位：记忆由模型读写实体图谱**

babyseat 是一个本地优先的 AI 聊天应用：核心为 Rust 编写的 `cliffvm` 程序（单 SQLite 文件），把用户文件、命令、HTTP、SQL 都表示为实体图谱（c1f 语言），模型通过 entity_query/read/write/create/update/delete 与 run_cliff 四类工具读写记忆，用自述 banner 跨轮次保留要点。默认后端为本地 Ollama，兼容任意 OpenAI 端点与 claude CLI 开发者模式；浏览器聊天页由 c1f view pack 构成，路由需签名 token。仅支持 macOS/Linux；main 分支正在重构为被动 messenger。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记忆为模型可编程的图结构（c1f 语言），含实体 CRUD 与 run_cliff 工具
- 默认本地 Ollama 后端，兼容任意 OpenAI-compatible 端点与 Anthropic 兼容端点
- 本地严格安全：仅监听 127.0.0.1，全部路由需签名 token，单 SQLite 文件存储
- 多座位/程序可共享图（本地 peers 与跨机 graphlink-bridge，TCP+TLS）

## 适用场景

- 在本地跑一个长期记忆的聊天助手，记忆由模型自己组织
- 让模型把文件、命令、HTTP、SQL 统一作为实体读写
- 多个座位或本地程序共享同一记忆图谱

## 场景标签

`Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L6: babyseat is an AI seat whose memory is a graph the model itself programs. You talk to one chat; the model answers th
> L26: - **The model works on the field, not on a prompt.** Field tools only: `entity_query`, `entity_read`, `entity_write
> L29: - **Your choice of model.** (Released 0.7.63; on `main` — not yet in a release — the reactor, not the seat, runs th

## 星数曲线

```mermaid
xychart-beta
    title "chedim/babyseat 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-21"]
    y-axis "stars" 21 --> 24
    line [23, 22, 22]
```

2026-11-22 23 → 2026-12-21 22（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b87ae5005590` · [字段定义](../../DATASET.md)*
