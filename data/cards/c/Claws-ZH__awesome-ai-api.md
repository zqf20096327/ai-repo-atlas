# Claws-ZH/awesome-ai-api

⭐ 109 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**每日探测的 200+ AI API 网关/中转站编目与排行清单**

以 awesome-list 形式收录 186 个 AI API 网关（中转站），通过每日自动探测 OpenAI 兼容的 /v1/models 端点验证 API 真实性，结合可达性、模型数、延迟与 30 天在线率生成排行榜；数据为 Git 历史追踪的结构化 JSON，含黑名单机制（两次独立举报+14 天响应期）、分类索引（市场/专长/支付）与基准测试脚本。MIT 许可、无付费排位、中英双语。供需要在多家网关间选型的开发者参考。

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

- 每日自动探测全部网关的 /v1/models 真实端点（88 个确认）
- 得分公式开源于 scripts/generate_leaderboard.py，原始数据 Git 追踪
- 黑名单与举报机制：两次独立举报+14 天运营方响应期
- 中英双语覆盖中国与全球市场，含引擎指纹识别

## 适用场景

- 我想找一家 OpenAI 兼容、支持支付宝/微信付款的国内中转 API
- 评估某网关是否真实可用、避免被跑路
- 为自己的网关提交收录并查看排名

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # awesome-ai-api
> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L66: **Total: 186 gateways** · 🔌 **88 with confirmed `/v1/models` endpoint** · 🟢 120 Verified · 🟡 4 Probable · 🧰 4 OSS ·

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 97 --> 110
    line [98, 99, 100, 102, 103, 104, 103, 106, 107, 108, 107, 108, 109, 109]
```

2026-11-26 98 → 2026-12-25 109（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `dc68ebcc7ca8` · [字段定义](../../DATASET.md)*
