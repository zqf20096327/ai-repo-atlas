# SamsSide/Durhack-2026

⭐ 3 · TypeScript · 推送 2026-11-15 · [GitHub](https://github.com/SamsSide/Durhack-2026) · 组织维护

** hackathon 项目：一句话生成 AI 国家自治的 3D 行星模拟**

DurHack 2026 黑客松作品，TypeScript 编写，24 小时内完成。用户输入一行文本或图片（由 Gemini 解读），生成约 1,200 个省的球形 Voronoi 星球；每个国家由独立 agent 治理，向 Gemini 请求 schema 校验后的决策，失败时回退到 autopilot。经济运行在 Solana devnet 上，每笔支付由各国自己的密钥签名。可切断国家网络连接，切断后按最后的认知继续运作，恢复后合并缺失年份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每国一个独立 agent，各自持有世界副本，通过消息总线发布事件
- Gemini 生成 schema 校验决策，失败回退 autopilot；断网状态与恢复合并机制
- Token-2022 世界货币部署在 Solana devnet，支付由各国密钥签名
- Gemini 撰写新闻并由唇形同步动画主播以克隆声音（ElevenLabs）播报

## 适用场景

- 输入一句话或一张图生成一个可交互观察的历史模拟星球
- 切断/恢复某国网络连接，观察信息缺失对国家决策的影响
- 观摩各国间基于链上签名的贸易与战争互动

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6: Terra Nova: a living planet where every nation is ruled by its own AI
> L92: - **One agent per nation** (and per general), each with its own replica of the world, publishing
> L129: - **Type or speak a decree** ("a plague", "a meteor", "a prophet") and Gemini interprets it; its

## 星数曲线

```mermaid
xychart-beta
    title "SamsSide/Durhack-2026 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `44e25a00ce5b` · [字段定义](../../DATASET.md)*
