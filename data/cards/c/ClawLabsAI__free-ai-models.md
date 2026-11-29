# ClawLabsAI/free-ai-models

⭐ 296 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**免费 LLM API 每日更新排行清单，附数据文件**

每日更新的免费 LLM API 清单：按可复算的开源评分文件排序，评分基于 Artificial Analysis 基准指数与 LM Arena 评分，并标注每个免费端点的服务方及其提示词训练/保留政策。数据以 models.json 形式每日重新生成并保留历史快照，id 采用 OpenRouter 格式可直接用于 OpenAI SDK、LiteLLM 及 Cline 等编码工具。仓库另附各免费 API 提供方的 base_url、限额与注意事项表，评分方法可通过 git clone 后本地重跑。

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

- models.json 每日重新生成并保留每日快照（data/history/）
- 评分文件 scoring/score.js 纯净可重跑，权重可修改后提交 PR
- 标注每个免费端点服务方是否会用提示词训练及保留时长
- 附 8 家免费 API 提供方的 base_url、限额与数据政策表

## 适用场景

- 为项目挑选免费 LLM API 并了解各家数据使用政策
- 程序化读取 models.json 自动选择支持工具调用且不训练的模型
- 通过 OpenRouter id 直接在 Cline/Aider 等工具中使用免费模型

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L34: > Last updated: **Sat, 28 Nov 2026 12:47:18 UTC** · 11 free chat models · ranked by the open score in this repo · f

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 23 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 229 --> 302
    line [243, 245, 246, 249, 251, 235, 260, 262, 263, 264, 266, 267, 269, 272, 275, 278, 280, 281, 285, 288, 290, 294, 296]
```

2026-10-27 243 → 2026-11-29 296（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `67588ac502c1` · [字段定义](../../DATASET.md)*
