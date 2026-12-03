# he-yufeng/IslandEscape

⭐ 10 · TypeScript · 推送 2026-08-04 · [GitHub](https://github.com/he-yufeng/IslandEscape) · 个人维护 · 中文 README

**四个 LLM 驱动 NPC 的 2D 像素风海岛生存交易游戏**

玩家与四名 LLM 驱动的 NPC 在岛上劳动、交易，先攒够 100 金币者乘船逃离。架构上把职责二分：LLM 只产出意图、对话、谈判风格等结构化提议，纯函数游戏引擎用 Zod schema 校验每个动作后才转移资源，防止模型编造余额或作弊。后端 Fastify+SQLite 为唯一状态源，浏览器发送动作、经 SSE 接收状态流；另有每日随机物价、弹幕 Boss 副本等机制。需自备 OpenAI 兼容 API key，默认走 OpenRouter 的 DeepSeek。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 提议/引擎裁决：NPC 动作经 Zod 校验后才执行，保持世界状态一致
- 友谊度作为真实状态影响 NPC 报价与结盟倾向
- 每日固定阶段循环（劳动/交易/结算/逃离）与弹幕 Boss 副本
- 纯函数引擎无需调用模型即可测试（vitest）

## 适用场景

- 体验与 LLM NPC 讨价还价的生存交易玩法
- 研究如何在游戏规则内约束 LLM 行为
- 学习 Fastify+Vue3 的服务端权威状态架构

## 场景标签

 · 领域:游戏/多智能体模拟

## 证据(README 行号)

> L10: You wash up on a small island with four strangers. Everyone needs the same thing: 100 coins to buy passage off the 
> L112: |AI agents|OpenAI-compatible API (DeepSeek via OpenRouter by default)|

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/IslandEscape 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-03 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `761c71328c32` · [字段定义](../../DATASET.md)*
