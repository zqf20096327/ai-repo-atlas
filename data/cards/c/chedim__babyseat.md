# chedim/babyseat

⭐ 22 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/chedim/babyseat) · 个人维护

**模型可编程的图记忆聊天应用：一个对话入口持久记住你的信息**

以 Rust 单程序 cliffvm 运行的本地聊天 seat：记忆以图中实体形式存储于单个 SQLite 文件，模型通过实体读写工具与 c1f 语言访问和修改自身记忆，banner 机制跨轮次保留要点而无需重放历史。默认后端为本地 Ollama，也支持任意 OpenAI 兼容端点，claude CLI 为开发者模式。提供浏览器聊天页、Home Assistant 组件与图共享（peers/graphlink）。仅支持 macOS/Linux，API 仍可能变动。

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

- 模型以四类实体工具读写图状记忆，记忆可由模型自身编程与重放
- 默认本地 Ollama 后端，页内下拉选模型，兼容任意 OpenAI 端点
- 单 SQLite 文件、监听 127.0.0.1、令牌签名的本地严格模式
- 多 seat/程序可共享图（peers、graphlink-bridge，TLS+token）

## 适用场景

- 本地运行一个能长期记住我的对话与文件的聊天助手
- 让模型自己组织和管理它对我的记忆结构
- 多个程序或设备共享同一份图记忆

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a7bfc1fd9171` · [字段定义](../../DATASET.md)*
