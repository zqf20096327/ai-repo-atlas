# emergencescience/histrategy

⭐ 41 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/emergencescience/histrategy) · [官网](https://emergence.science/play/histrategy) · 组织维护 · 中文 README

**面向玩家的 LLM 驱动历史策略游戏（三国/罗马/南明）**

开源的 AI 历史策略游戏，包含三国（207 AD）、罗马三头同盟（44 BC）、南明（1645 AD）三个剧本，支持中英双语。FastAPI 服务器 + Web UI 架构，房间持久化于 SQLite/PostgreSQL，通过 HTTP API 对外提供接口。默认 V3 引擎采用确定性结算叠加宏观策略 LLM 模拟，V2 为纯确定性结算可离线运行；无模型 key 时可用确定性结算与回退编年史测试。提供源码与 Docker Compose 两种运行方式，南明剧本云端服务已停，需自建运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个历史剧本，服务器与 Web UI 支持中英双语
- V3 引擎：确定性基线 + 宏观策略 LLM 模拟；V2 可无 LLM 离线运行
- 持久化房间可通过 HTTP API 恢复，外部 agent 可借 HTTP API 开设多人游戏
- 提供 /advisor 与 /advisor-stream（SSE）势力顾问接口

## 适用场景

- 本地自建游玩 LLM 驱动的三国/罗马/南明策略游戏
- 让聊天 agent 托管多人游戏房间并转发玩家指令
- 离线或测试场景下用确定性引擎做平衡调整

## 场景标签

 · 领域:游戏/叙事娱乐

## 证据(README 行号)

> L3: **An open-source, AI-powered historical strategy game.**
> L90: - **AI NPCs**: Opposing warlords make their own decisions based on personality and situation.

## 星数曲线

```mermaid
xychart-beta
    title "emergencescience/histrategy 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-25"]
    y-axis "stars" 36 --> 42
    line [37, 38, 39, 40, 41, 41]
```

2026-11-26 37 → 2026-12-25 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `248de2b10800` · [字段定义](../../DATASET.md)*
