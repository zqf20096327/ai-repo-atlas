# Claws-ZH/awesome-ai-api

⭐ 108 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**200+ AI API 网关的中转站清单与每日可达性排行**

以清单形式聚合 AI API 网关（中转站）：每日定时探测各网关的 OpenAI 兼容 /v1/models 端点，结合延迟、模型数、30 天存活率计算评分并自动生成排行榜，另含引擎指纹（one-api/new-api 等）、支付方式分类、黑名单与举报机制。中英双语，覆盖欧美与中国市场。内容 MIT 许可，无付费位，网关经 PR 提交或自动发现收录；README 提示该行业存在跑路风险，建议小额充值验证。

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

- 每日自动探测 186 个网关的 /v1/models 真实端点并生成排行榜
- 评分公式公开于 scripts/generate_leaderboard.py，原始数据有 Git 历史可追溯
- 黑名单机制：两次独立举报加 14 天运营方响应期即拉黑
- 按目标市场、专业方向、支付方式多维分类

## 适用场景

- 挑选一个 OpenAI 兼容接口访问多家模型
- 在中国市场选择支持支付宝/微信支付的网关
- 充值前核实某中转站是否真实可用、是否有跑路记录
- 向清单提交自己的网关或举报欺诈网关

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L66: **Total: 186 gateways** · 🔌 **90 with confirmed `/v1/models` endpoint** · 🟢 122 Verified · 🟡 4 Probable · 🧰 4 OSS ·
> L131: A third-party service that exposes Claude, GPT, Gemini, DeepSeek, Qwen, and other frontier LLMs through a **single

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23"]
    y-axis "stars" 93 --> 109
    line [94, 98, 99, 100, 102, 103, 104, 103, 106, 107, 108, 107, 108, 108]
```

2026-11-24 94 → 2026-12-23 108（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `02f006cd2d07` · [字段定义](../../DATASET.md)*
