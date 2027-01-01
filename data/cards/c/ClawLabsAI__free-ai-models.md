# ClawLabsAI/free-ai-models

⭐ 348 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 排名清单，附评分方法**

每日更新的免费 AI 模型清单：收录当前可用的免费 LLM API，用开源评分脚本（结合 Artificial Analysis 基准指数与 LM Arena 评分）每日排序，并标注每个免费端点背后的服务提供方及其是否会用用户 prompt 训练、保留时长与实时可用状态。数据以 models.json 形式发布并保留每日快照，可用 curl/jq、JS、Python（OpenAI SDK 指向 OpenRouter）读取；评分权重可修改后重跑。面向需要选择免费模型接入的开发者。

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

- 每日重算的开放质量评分，方法为可读可重跑的 scoring/score.js
- 标注各免费端点服务方是否用 prompt 训练及数据保留时长
- data/models.json 每日生成并保留历史快照，含实时健康状态
- 模型 id 为 OpenRouter id，可直接用于 OpenAI SDK、LiteLLM、Cline 等工具

## 适用场景

- 为应用挑选当前评分最高且不用数据训练的免费模型
- 接入 Cline/Aider 等编码工具时查找可用的免费模型 id
- 核对各免费 API 提供方的限额与数据政策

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
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 296 --> 352
    line [300, 304, 307, 308, 312, 315, 316, 317, 318, 320, 322, 323, 324, 325, 329, 330, 333, 336, 338, 342, 345, 346, 348]
```

2026-12-03 300 → 2027-01-01 348（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `eb56f30bc9f1` · [字段定义](../../DATASET.md)*
