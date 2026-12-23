# ClawLabsAI/free-ai-models

⭐ 329 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**免费 LLM API 每日更新清单：按质量评分排序并标注数据政策**

每日更新的免费 LLM API 清单：以可复算的评分文件（基准测试与 LM Arena 评分混合）对模型排序，并标注各免费端点的服务方是否可能用用户提示训练、保留时长、上下文/输出上限、工具支持与当天是否可用。数据以 models.json 形式提供并保留每日快照，模型 id 为 OpenRouter id，可直接用于 OpenAI SDK、LiteLLM 与 Cline 等编码工具。README 另附各直连服务商的免费额度与限制表。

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

- 每日重新生成的 models.json 评分数据与历史快照
- 标注每个免费端点的提示词训练政策与保留时长
- 评分方法为可读可运行的纯函数脚本，支持自行调整权重
- 附 OpenRouter/Groq/Google AI Studio 等直连端点的免费额度表

## 适用场景

- 挑选支持工具调用且不训练用户数据的免费模型
- 在应用中以 OpenRouter id 直接接入免费模型端点
- 按项目需求重新计算或调整免费模型排名

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L32: ## Free models (auto-updated daily)

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 281 --> 333
    line [285, 288, 290, 294, 296, 298, 301, 300, 304, 307, 308, 312, 315, 316, 317, 318, 320, 322, 323, 324, 325, 329]
```

2026-11-24 285 → 2026-12-23 329（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d1faef4a0cbb` · [字段定义](../../DATASET.md)*
