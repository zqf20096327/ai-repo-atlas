# Claws-ZH/awesome-ai-api

⭐ 109 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**AI API 中转网关策展清单：每日探测并排行 188 个网关**

以 awesome list 形式收录 AI API 网关/中转站，核心机制是每日定时对每个条目探测真实的 OpenAI 兼容 /v1/models 端点，结合可达性、延迟、30 天在线率与模型数生成自动排行榜，并标注检测到的引擎（new-api/one-api/dify 等）。提供按市场、专长、支付方式的分类、黑名单与举报流程、基准测试脚本及 JSON 原始数据。面向需要在官方与中转渠道间选择的开发者，README 明确提示网关跑路风险，建议小额充值验证。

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

- 每日自动探测 /v1/models 端点，89/188 个网关经端点确认
- 排行榜由 scripts/generate_leaderboard.py 公式生成，原始数据经 Git 历史追踪
- 收录黑名单机制：两次独立举报 + 14 天运营方响应期
- 按目标市场、专长（Claude Code 兼容/低延迟/低价/隐私）与支付方式分类

## 适用场景

- 为需要 Claude/GPT/Gemini API 的项目挑选可用的中转网关
- 国内开发者找支持支付宝/微信付款的 API 渠道
- 自查托管网关是否仍在线、是否真的提供真实模型
- 提交新网关或举报跑路网关参与共建

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # awesome-ai-api
> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L58: Auto-generated daily at **10:00 SGT (UTC+8)** from live probes. See methodology · history · raw data.

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-27"]
    y-axis "stars" 99 --> 110
    line [100, 102, 103, 104, 103, 106, 107, 108, 107, 108, 109, 109]
```

2026-11-28 100 → 2026-12-27 109（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b2341beba63e` · [字段定义](../../DATASET.md)*
