# ClawLabsAI/free-ai-models

⭐ 333 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 清单，附数据文件与评分脚本**

维护一份每日更新的免费模型（免费 LLM API）清单，按开源评分排序，并记录各托管方是否会用用户提示词做训练及留存时长。核心产出为 data/models.json 数据文件（每日重生成并保留历史快照）与 scoring/score.js 评分脚本（合并 Artificial Analysis 基准与 LM Arena 评分，可本地重跑）；列出 OpenRouter、Groq 等免费额度和调用端点；不需要 API key 即可读取，数据仅来自公开官方 API。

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

- 每日重生成的 models.json 数据文件与历史快照
- 可读可改的评分脚本，基准与 Arena 按 55/45 混合
- 每行标注托管方数据政策（是否训练、留存时长）
- 模型 id 为 OpenRouter id，可直接用于 OpenAI SDK 与编码工具

## 适用场景

- 查找当前可用的免费模型 API 及其额度限制
- 检查某个免费端点是否会用我的提示词做训练
- 用自己的权重重算并调整模型排名

## 场景标签

`精选清单` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L180: The whole method is `scoring/score.js` (pure: no network,

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 286 --> 337
    line [290, 294, 296, 298, 301, 300, 304, 307, 308, 312, 315, 316, 317, 318, 320, 322, 323, 324, 325, 329, 330, 333]
```

2026-11-26 290 → 2026-12-25 333（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `71412a0acda9` · [字段定义](../../DATASET.md)*
