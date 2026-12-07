# emergencescience/histrategy

⭐ 39 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/emergencescience/histrategy) · [官网](https://emergence.science/play/histrategy) · 组织维护 · 中文 README

**面向玩家的 LLM 驱动历史叙事策略游戏**

开源 AI 历史策略游戏：以 FastAPI 服务器 + Web UI 运行，玩家扮演角色，LLM 驱动 AI 势力依据个性与局势自主决策。内置三国、罗马三巨头、南明（山河鼎革）三个剧本，中英双语。结算采用确定性基线加宏观策略 LLM 模拟的 V3 引擎，无密钥时可用确定性结算与后备编年史运行；本地持久化用 SQLite，可选 PostgreSQL，亦提供 Docker Compose 部署与 HTTP API 供外部 agent 开多人房。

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

- 三个剧本（三国/罗马三巨头/南明），服务器与 UI 中英双语
- V3 引擎：确定性结算 + 宏观策略 LLM 模拟；无模型密钥可离线测试
- AI NPC 依据个性与局势自主决策
- HTTP API 支持外部 AI agent 托管多人游戏

## 适用场景

- 本地自托管游玩三国或罗马叙事策略游戏
- 中文玩家体验南明剧本（需自建服务器）
- 让聊天 agent 通过 REST API 为多人开房托管游戏
- 离线/测试场景下用确定性引擎调平衡

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source, AI-powered historical strategy game.**
> L75: - **AI NPCs**: Opposing warlords make their own decisions based on personality and situation.
> L52: |Engine|Description|LLM|Best For|

## 星数曲线

```mermaid
xychart-beta
    title "emergencescience/histrategy 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-11-30", "2026-12-06", "2026-12-07"]
    y-axis "stars" 33 --> 40
    line [34, 36, 37, 38, 39, 39]
```

2026-11-07 34 → 2026-12-07 39（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `63be6e3034cc` · [字段定义](../../DATASET.md)*
