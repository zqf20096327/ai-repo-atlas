# emergencescience/histrategy

⭐ 39 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/emergencescience/histrategy) · [官网](https://emergence.science/play/histrategy) · 组织维护 · 中文 README

**开源 LLM 驱动的历史叙事策略游戏（三国/罗马/南明）**

开源 AI 历史策略游戏，玩家扮演 207 年三国、44 BC 罗马三头同盟或 1645 年南明势力，以文字指令推进回合。默认 V3 引擎采用确定性结算加 LLM 非线性叙事层并带防护栏，V2 为纯确定性离线结算。提供 FastAPI 服务器、Web 房间 UI、本地 SDK（Room/DirectEngine）、Agent 集成与技能包，支持 OpenAI 兼容端点与 PostgreSQL，MIT 许可。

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

- V3 混合引擎：确定性结算 + LLM 叙事层 + 防护栏
- 三个历史剧本，支持英文/中文双语
- AI NPC 按性格与局势自主决策
- 面向 Hermes/OpenClaw 等 agent 提供技能安装

## 适用场景

- 本地自托管一局三国/罗马/南明叙事策略游戏
- 无模型密钥时用确定性引擎离线测试与数值调平
- 让 AI agent 在聊天中主持多人策略游戏

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **An open-source, AI-powered historical strategy game.**
> L70: |**V3** (default)|Hybrid: deterministic base + LLM nonlinear layer + guardrails|When configured|**Production play**
> L93: - **AI NPCs**: Opposing warlords make their own decisions based on personality and situation.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `1afe32f753f1` · [字段定义](../../DATASET.md)*
