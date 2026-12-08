# Claws-ZH/awesome-ai-api

⭐ 103 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**开发者选型 AI API 中转站：每日探测的 189 家网关排行榜**

以 awesome-list 形式维护的 AI API 网关/中转站目录：每日定时探测约 189 家网关的 OpenAI 兼容 /v1/models 端点，生成包含地区、模型、引擎指纹、支付方式、延迟、评分与 30 天稳定性的排行榜，并区分 Verified/Probable/OSS/Needs review 等状态。数据由脚本自动生成且 Git 历史可追溯，社区可经 PR 提交网关与举报，项目另维护黑名单与基准测试脚手架。面向需要在国内外中转服务中做选择的开发者。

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

- 每日自动探测 /v1/models 端点并生成排行榜（189 家网关、92 家确认真实 API）
- 记录网关引擎指纹（new-api/one-api/dify/litellm 等）
- 评分公式公开于 generate_leaderboard.py，原始数据 Git 可追溯
- 黑名单机制：两次独立举报加 14 天运营方响应期

## 适用场景

- 挑选一家支持微信/支付宝付款的 Claude 或 GPT 中转 API
- 核实某家中转站是否真的暴露可用的 OpenAI 兼容接口
- 上报跑路或质量恶化的网关并查看黑名单证据

## 场景标签

`模型评测` `精选清单` · 领域:评测与运维

## 证据(README 行号)

> L3: > The world's largest open-source hub for AI API gateways & reseller reviews.
> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L58: Auto-generated daily at **10:00 SGT (UTC+8)** from live probes. See methodology · history · raw data.

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 86 --> 105
    line [87, 88, 89, 90, 91, 92, 93, 94, 98, 99, 100, 102, 103, 104, 104]
```

2026-11-08 87 → 2026-12-08 104（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `991c5a1cfa07` · [字段定义](../../DATASET.md)*
