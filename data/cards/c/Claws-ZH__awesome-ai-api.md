# Claws-ZH/awesome-ai-api

⭐ 100 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**面向 AI API 网关使用者的每日探测排行榜与策展清单**

收录 188 个 AI API 网关/中转站的策展清单与排行榜：每日定时探测每个网关的 OpenAI 兼容 `/v1/models` 端点，结合可达性、延迟、30 天在线率与模型数量生成评分，公开评分公式脚本与原始数据，并维护黑名单机制（两次独立举报+运营方响应窗口）。提供双语内容、按市场/支付方式/专长的分类、基准测试脚本与 PR 提交渠道；快选表覆盖全球、国内、自托管与推理等场景。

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

- 每日自动探测全部网关的 `/v1/models` 端点真伪
- 评分公式公开于 `scripts/generate_leaderboard.py`，数据 Git 历史可追溯
- 黑名单机制：两次独立举报+14 天运营方响应窗口
- 按市场、专长、支付方式多维分类并附基准测试框架

## 适用场景

- 挑选支持微信/支付宝付款的 Claude/GPT/Gemini 中转 API
- 查询某个网关是否提供真实的 OpenAI 兼容接口
- 为多个网关对比延迟与在线率指标
- 举报跑路或有欺诈行为的网关

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # awesome-ai-api
> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L66: **Total: 188 gateways** · 🔌 **91 with confirmed `/v1/models` endpoint** · 🟢 122 Verified · 🟡 4 Probable · 🧰 4 OSS ·

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 81 --> 101
    line [82, 83, 84, 83, 82, 87, 88, 89, 90, 91, 92, 93, 94, 98, 99, 100, 100]
```

2026-10-27 82 → 2026-11-29 100（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e2a0b294e61d` · [字段定义](../../DATASET.md)*
