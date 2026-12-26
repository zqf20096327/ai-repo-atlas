# chedim/babyseat

⭐ 22 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/chedim/babyseat) · 个人维护

**模型可编程的图结构记忆聊天系统，提供浏览器对话界面**

以 Rust 程序 cliffvm 为核心的本地聊天应用：模型通过四个实体工具读写图结构记忆，记忆存于单个 SQLite 文件，用 c1f 语言编写的包构成界面与数据。默认后端为本地 Ollama，也支持任意 OpenAI 兼容端点；仅监听 127.0.0.1，路由需签名 token。提供 pip、安装脚本、Docker、二进制与源码五种安装方式。不支持 Windows；0.7 Python 版本已退役。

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

- 模型通过 entity_query/write/create 等工具读写图记忆
- 默认本地 Ollama 后端，兼容任意 OpenAI 端点
- 单个 SQLite 文件存储全部记忆，监听 127.0.0.1 且需签名 token
- pip/installer/Docker/二进制/源码五种安装途径

## 适用场景

- 本地运行一个带持久图记忆的聊天助手
- 让模型通过工具管理文件、HTTP、SQL 等实体
- 多座位/多程序通过共享图或 graphlink-bridge 互联

## 场景标签

`Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L6: babyseat is an AI seat whose memory is a graph the model itself programs. You talk to one chat; the model answers th
> L29: - **Your choice of model.** (Released 0.7.63; on `main` — not yet in a release — the reactor, not the seat, runs th

## 星数曲线

```mermaid
xychart-beta
    title "chedim/babyseat 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-27 22 → 2026-12-26 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `81037076be89` · [字段定义](../../DATASET.md)*
