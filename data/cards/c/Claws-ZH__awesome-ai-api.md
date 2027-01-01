# Claws-ZH/awesome-ai-api

⭐ 112 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**200+ AI API 网关/中转站清单：每日探测接口可用性并排名**

面向开发者与 AI API 采购者的中转站编目仓库：收录 182 个 AI API 网关，每日定时对每家探测 OpenAI 兼容的 /v1/models 端点，生成包含区域、模型数、引擎指纹、支付方式、延迟与 30 天在线率的排行榜与历史快照；数据以结构化 JSON 与 Git 历史公开，评分公式存放于脚本中；另有黑名单机制（两次独立举报+14 天运营方回应期）与基准测试框架。仅为主观评审与探测数据，不含任何安装或运行组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日自动探测 /v1/models 端点并生成排行榜（10:00 SGT）
- 公开评分公式脚本 generate_leaderboard.py 与原始数据快照
- 黑名单机制：两次独立举报加 14 天回应期收录
- 按市场、专业方向、支付方式三类目组织清单

## 适用场景

- 选一个能用支付宝/微信付款的 Claude/GPT/Gemini 中转 API
- 查某网关是否真的提供真实可用的 OpenAI 兼容接口
- 提交受骗网关进入黑名单公示
- 给自己运营的网关提交 PR 收录

## 场景标签

`精选清单` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: > The world's largest open-source hub for AI API gateways & reseller reviews.
> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L66: **Total: 182 gateways** · 🔌 **84 with confirmed `/v1/models` endpoint** · 🟢 117 Verified · 🟡 4 Probable · 🧰 4 OSS ·

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 99 --> 113
    line [100, 102, 103, 104, 103, 106, 107, 108, 107, 108, 109, 112, 112]
```

2026-12-02 100 → 2027-01-01 112（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1cf435dc19d4` · [字段定义](../../DATASET.md)*
