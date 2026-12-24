# Claws-ZH/awesome-ai-api

⭐ 109 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**200+ AI API 网关的中转站清单：每日探测、评分与黑名单**

以 awesome-list 形式编目 AI API 网关/中转站：每日 10:00 SGT 自动探测各网关的 OpenAI 兼容 /v1/models 端点，结合可达性、延迟、模型数与 30 天在线率生成评分榜单（187 个网关、90 个已确认端点）。提供 Quick Picks 场景推荐、按市场/专业/支付方式分类、黑名单机制（两次独立举报+14 天申诉期）与基准测试脚本。MIT 许可、无付费排位、双语。面向需要选购中转 API 的开发者。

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

- 每日自动探测 /v1/models 端点，生成 187 网关评分榜单
- 评分公式公开于 scripts/generate_leaderboard.py
- 黑名单机制：公开证据+两次独立举报+14 天申诉期
- 按市场、专业方向、支付方式三维分类与场景化 Quick Picks

## 适用场景

- 挑选支持支付宝/微信支付的大模型 API 中转站
- 识别某个 API 网关是否真实提供 OpenAI 兼容端点
- 遇到跑路网关时提交证据上报黑名单

## 场景标签

`精选清单` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L66: **Total: 187 gateways** · 🔌 **90 with confirmed `/v1/models` endpoint** · 🟢 122 Verified · 🟡 4 Probable · 🧰 4 OSS ·
> L125: > 📌 **Want your gateway listed?** Open a PR with a filled gateway template. We accept any provider that meets our 

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 93 --> 110
    line [94, 98, 99, 100, 102, 103, 104, 103, 106, 107, 108, 107, 108, 109]
```

2026-11-25 94 → 2026-12-24 109（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `875db7b1f730` · [字段定义](../../DATASET.md)*
