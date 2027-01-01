# ClawLabsAI/free-ai-models

⭐ 348 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**面向开发者：每日更新的免费 LLM API 排名清单与开放评分**

每日更新的免费 AI 模型（免费 LLM API）清单，按仓库内公开的评分算法对模型排名，并标注每个免费端点的服务方、数据使用政策（是否用提示词训练）与保留时长。数据以 data/models.json 形式发布并保留每日快照；评分方法在 scoring/score.js 中可读可重跑，通过 GitHub Action 每日重建排名。维护方另提供一个 OpenAI 兼容的托管路由 ZeroLimitAI。MIT 许可，克隆后用 npm 即可运行评分与测试。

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

- 每日重建的排名数据 models.json，含每日历史快照
- 开放评分算法（benchmarks 与 Arena 混合 55/45），可修改权重重跑
- 每行标注服务方是否用提示词训练及保留时长
- 支持通过 jq/curl、JavaScript、Python（OpenAI SDK）读取数据

## 适用场景

- 为项目挑选支持工具调用且不用数据训练的免费模型
- 查看某个免费端点背后的服务方与数据政策
- 复现或修改评分权重后重新生成排名

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L178: The whole method is `scoring/score.js` (pure: no network,

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 296 --> 352
    line [300, 304, 307, 308, 312, 315, 316, 317, 318, 320, 322, 323, 324, 325, 329, 330, 333, 336, 338, 342, 345, 346, 348]
```

2026-12-03 300 → 2027-01-01 348（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `02625b0a721f` · [字段定义](../../DATASET.md)*
