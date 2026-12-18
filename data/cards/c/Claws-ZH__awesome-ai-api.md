# Claws-ZH/awesome-ai-api

⭐ 108 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**面向 AI API 中转站选型的每日探测排名清单**

收录 186 个 AI API 网关/中转站的策展清单，每日定时探测每个网关的 OpenAI 兼容 /v1/models 端点，结合可达性、延迟、30 天在线率与真实模型数生成排行榜；提供双语内容、评分公式脚本、黑名单举报机制与基准测试工具。面向需要在众多中转站中选型的开发者，强调无付费置顶、原始数据走 Git 历史追踪，并提示行业跑路风险。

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

- 每日自动探测 /v1/models 端点验证真实 API
- 186 个网关排行榜含评分、延迟与引擎指纹
- 黑名单机制：两次独立举报加 14 天响应期
- 开源基准测试脚本与公开评分公式

## 适用场景

- 为接入 Claude/GPT/Gemini 选择中转站前做可达性核验
- 查找支持支付宝/微信付款的国内网关
- 提交跑路或虚假模型网关的举报

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: > The world's largest open-source hub for AI API gateways & reseller reviews.
> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L66: **Total: 186 gateways** · 🔌 **88 with confirmed `/v1/models` endpoint** · 🟢 120 Verified · 🟡 4 Probable · 🧰 4 OSS ·

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 90 --> 109
    line [91, 92, 93, 94, 98, 99, 100, 102, 103, 104, 103, 106, 107, 108, 107, 108]
```

2026-11-19 91 → 2026-12-18 108（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `871dd04418fc` · [字段定义](../../DATASET.md)*
