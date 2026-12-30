# ClawLabsAI/free-ai-models

⭐ 345 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**免费 LLM API 每日更新的排名清单，附数据 JSON**

每日更新的免费 LLM API 清单：按公开基准指数与 LM Arena 评分合成的开放评分排名 15 个免费聊天模型，并标注每个托管方是否会用用户提示词训练及保留时长。数据以 models.json 逐日重生成并保留历史快照，评分方法为可读可重跑的纯 JS 脚本，可通过 npm 测试与重建排名。附各托管方 base_url、免费额度与限制表，以及 ZeroLimitAI 托管路由的实时状态列。MIT 许可，读取数据无需 API key。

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

- models.json 每日重生成，历史快照存于 data/history/
- 开放评分脚本 score.js 可改权重并重跑排名
- 逐模型标注托管方数据使用政策与提示词保留时长
- 附 OpenRouter/Groq/Google AI Studio 等免费额度与限制表

## 适用场景

- 选免费 LLM API 前查看哪个托管不会用我的提示词训练
- 用 jq 或脚本读取当日最佳免费模型 id
- 接入 Cline/Aider 等编码工具时挑支持工具调用的免费模型
- 对评分权重有异议时改脚本重跑并提交 PR

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L180: The whole method is `scoring/score.js` (pure: no network,

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 294 --> 349
    line [298, 301, 300, 304, 307, 308, 312, 315, 316, 317, 318, 320, 322, 323, 324, 325, 329, 330, 333, 336, 338, 342, 345]
```

2026-12-01 298 → 2026-12-30 345（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `687cc56295a8` · [字段定义](../../DATASET.md)*
