# Claws-ZH/awesome-ai-api

⭐ 108 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**给开发者提供 186 个 AI API 中转网关的每日自动探测排行榜**

以 awesome list 形式维护的 AI API 网关/中转站目录：每日定时对收录网关做 OpenAI 兼容 /v1/models 端点探测，按可达性、真实模型数、延迟与 30 天存活率计算评分，生成排行榜、JSON 原始数据与历史快照。面向需要选购第三方 API 中转服务的开发者，按市场（全球/中国）、支付方式（支付宝/微信/加密货币）、专长类别组织条目，并维护社区举报驱动的黑名单。README 同时给出选购风险提示（不建议大额预充值）。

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

- 每日自动探测各网关 /v1/models 端点并生成排行榜（186 个网关、90 个确认真实 API）
- 评分公式公开于 scripts/generate_leaderboard.py，原始数据有 Git 历史追踪
- 按市场、支付方式、专长（Claude Code 兼容、低延迟、隐私等）分类
- 社区举报机制 + blacklist.json 黑名单

## 适用场景

- 挑选支持支付宝/微信付款的 Claude/GPT/Gemini 中转 API
- 搭建自托管网关前参考 one-api/new-api 等引擎的使用分布
- 在充值前核验某中转站是否有真实可用的 API 端点
- 向社区举报跑路或数据泄露的网关

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # awesome-ai-api
> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L56: ## 🏆 Full Leaderboard

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 91 --> 109
    line [92, 93, 94, 98, 99, 100, 102, 103, 104, 103, 106, 107, 108, 107, 108, 108]
```

2026-11-21 92 → 2026-12-20 108（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ade09ad30867` · [字段定义](../../DATASET.md)*
