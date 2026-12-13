# Claws-ZH/awesome-ai-api

⭐ 107 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**为开发者精选200+ AI API中转站并每日探测榜单**

以 awesome list 形式维护的 AI API 网关/中转站目录：每日定时探测各网关的 OpenAI 兼容 /v1/models 端点，生成带评分、延迟、支付方式、引擎指纹（one-api/new-api 等）的排行榜，附分类索引、评测方法论、黑名单机制与基准测试脚本。中英双语，数据以结构化 JSON 与 Git 历史快照发布，接受社区 PR 提交与骗局举报。README 含风险提示：排名不担保网关偿付能力，建议小额充值验证。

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

- 每日自动探测 189 个网关的 /v1/models 真实端点（92 个确认）
- 评分公式公开于 scripts/generate_leaderboard.py，数据 Git 历史可追溯
- 黑名单机制：两次独立举报加14天回应期即收录
- 中英双语，覆盖全球与中国市场

## 适用场景

- 选一个国内可付款的 Claude/GPT 中转 API
- 上线前核验某网关是否提供真实可用端点
- 提交新网关或举报跑路服务商

## 场景标签

`精选清单` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L56: ## 🏆 Full Leaderboard
> L66: **Total: 189 gateways** · 🔌 **92 with confirmed `/v1/models` endpoint** · 🟢 123 Verified · 🟡 4 Probable · 🧰 4 OSS ·

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 16 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 88 --> 108
    line [89, 90, 91, 92, 93, 94, 98, 99, 100, 102, 103, 104, 103, 106, 107, 107]
```

2026-11-14 89 → 2026-12-13 107（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8543b4de676e` · [字段定义](../../DATASET.md)*
