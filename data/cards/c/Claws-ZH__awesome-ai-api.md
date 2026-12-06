# Claws-ZH/awesome-ai-api

⭐ 103 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**AI API 网关/中转站目录：每日探测并排序 187 家服务**

以清单形式收录 187 个 AI API 网关与中转站，由每日定时探测生成排行榜：检查各网关是否提供真实可用的 OpenAI 兼容 /v1/models 端点，记录区域、模型、引擎指纹、支付方式、延迟与 30 天在线率，并给出评分公式与黑名单机制。面向需要在大量中转服务中做选择的用户，支持中英双语、社区 PR 提交网关、以 JSON 与 Git 历史公开原始数据。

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

- 每日自动探测 187 个网关的 /v1/models 端点真实性
- 排行榜含延迟、模型数、引擎指纹（new-api/one-api 等）与 30 天在线率
- 评分公式开源在 scripts/generate_leaderboard.py，无付费置顶
- 黑名单机制：两次独立举报加 14 天运营方响应窗口

## 适用场景

- 在数百个 API 中转站中筛选可用且稳定的接入点
- 查找支持微信/支付宝付款的 Claude、GPT、Gemini 中转服务
- 提交自己的网关进入收录或举报欺诈网关

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # awesome-ai-api
> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L66: **Total: 187 gateways** · 🔌 **92 with confirmed `/v1/models` endpoint** · 🟢 123 Verified · 🟡 4 Probable · 🧰 4 OSS ·

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 15 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 80 --> 105
    line [82, 87, 88, 89, 90, 91, 92, 93, 94, 98, 99, 100, 102, 103, 103]
```

2026-11-06 82 → 2026-12-06 103（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3957d08fbb47` · [字段定义](../../DATASET.md)*
