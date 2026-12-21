# Claws-ZH/awesome-ai-api

⭐ 108 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**AI API 网关/中转站清单：每日探测接口真实性并排名**

收录 184 个 AI API 网关（中转站）的策展清单，每日定时探测各网关的 OpenAI 兼容 /v1/models 端点，结合可达性、模型数、延迟与 30 天在线率计算排行榜评分，并标注检测到的引擎（new-api/one-api/dify 等）。按目标市场、专项与支付方式分类，提供黑名单机制（两次独立举报+14 天响应窗口）、基准测试脚本与原始数据快照，中英双语，接受社区 PR 补充条目。面向需要在众多中转服务中做选择的开发者。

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

- 每日自动探测 184 个网关的 /v1/models 真实端点（89 个已确认）
- 评分公式公开于 scripts/generate_leaderboard.py，数据 Git 历史可追溯
- 黑名单机制：两次独立举报加 14 天运营方响应期
- 提供基准测试脚本（延迟/吞吐/可靠性/计价一致性）

## 适用场景

- 挑一家支持支付宝/微信付款的中转 API 时查可达性排名
- 上量充值前核验某网关 30 天在线与延迟记录
- 为接入 Claude/GPT/Gemini 的统一接口选服务商
- 发现中转站跑路后在黑名单提交举报证据

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L66: **Total: 184 gateways** · 🔌 **89 with confirmed `/v1/models` endpoint** · 🟢 121 Verified · 🟡 4 Probable · 🧰 4 OSS ·

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 92 --> 109
    line [93, 94, 98, 99, 100, 102, 103, 104, 103, 106, 107, 108, 107, 108, 108]
```

2026-11-22 93 → 2026-12-21 108（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `289a8b7b8e00` · [字段定义](../../DATASET.md)*
