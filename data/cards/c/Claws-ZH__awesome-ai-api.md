# Claws-ZH/awesome-ai-api

⭐ 102 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**面向 AI API 网关使用者的中转站每日探测排行榜清单**

收录 200+ 个 AI API 网关/中转站的策展清单，每日自动探测各网关的 OpenAI 兼容 /v1/models 端点并生成排行榜，评分综合可达性、真实端点确认、延迟与 30 天在线率，公式脚本公开。按目标市场、专项、支付方式分类，提供场景化快速推荐、黑名单机制与基准测试数据。双语（中/英）、MIT 许可、社区 PR 驱动。使用者主要是需要在众多中转服务中做选择的用户。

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

- 每日自动探测各网关 /v1/models 真实端点，区分真实 API 与营销页面
- 评分公式公开于 scripts/generate_leaderboard.py，数据有 Git 历史快照
- 按市场/专项/支付方式分类，含场景化 Quick Picks 推荐
- 社区举报机制：两次独立举报+14 天响应期进入黑名单

## 适用场景

- 对比不同中转站的真实可用性与延迟后再充值
- 寻找支持微信/支付宝付款或开发票的国内网关
- 提交诈骗网关证据加入黑名单
- 为自己的网关提交 PR 申请收录

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # awesome-ai-api
> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L66: **Total: 184 gateways** · 🔌 **87 with confirmed `/v1/models` endpoint** · 🟢 118 Verified · 🟡 4 Probable · 🧰 4 OSS ·

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04"]
    y-axis "stars" 80 --> 104
    line [84, 83, 82, 87, 88, 89, 90, 91, 92, 93, 94, 98, 99, 100, 102, 102]
```

2026-11-01 84 → 2026-12-04 102（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c2998cf62714` · [字段定义](../../DATASET.md)*
