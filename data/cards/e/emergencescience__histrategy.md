# emergencescience/histrategy

⭐ 41 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/emergencescience/histrategy) · [官网](https://emergence.science/play/histrategy) · 组织维护 · 中文 README

**AI 驱动的历史叙事策略游戏，含三国、罗马与南明剧本**

开源的 LLM 叙事策略游戏，提供 207 年三国、公元前 44 年罗马三巨头、1645 年南明（山河鼎革）三个剧本，支持英文与中文。玩家扮演势力指挥官，AI NPC 按个性与局势自主决策，顾问端点生成局势提案与编年史。V3 引擎结合确定性结算与宏观策略 LLM 模拟，V2 为纯确定性引擎（可离线/测试）。基于 FastAPI 服务器与 SQLite/PostgreSQL 持久化，可本地源码运行或 Docker Compose 部署；南明剧本云端服务已停止，需自建运行。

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

- 三个历史剧本，服务器与 Web UI 支持英文和中文
- V3 引擎：确定性基线 + 宏观策略 LLM 模拟；V2 无 LLM 可离线运行
- AI NPC 基于个性与局势自主决策，顾问端点支持 JSON 与 SSE 流式输出
- HTTP API 设计使外部 AI Agent 可托管多人游戏

## 适用场景

- 本地自建游玩三国或罗马历史策略剧本
- 让聊天 Agent 通过 REST API 为多个玩家托管游戏房间
- 离线环境下用确定性引擎测试与平衡调整

## 场景标签

 · 领域:游戏/AI 叙事

## 证据(README 行号)

> L3: **An open-source, AI-powered historical strategy game.**
> L89: - **AI NPCs**: Opposing warlords make their own decisions based on personality and situation.

## 星数曲线

```mermaid
xychart-beta
    title "emergencescience/histrategy 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-24"]
    y-axis "stars" 36 --> 42
    line [37, 38, 39, 40, 41, 41]
```

2026-11-25 37 → 2026-12-24 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dcf2dc7b9cbe` · [字段定义](../../DATASET.md)*
