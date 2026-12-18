# ClawLabsAI/free-ai-models

⭐ 322 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 排名清单，附数据文件与评分方法**

一份每日更新的免费 AI 模型（免费 LLM API）清单：按开源评分脚本对 14 个免费聊天模型排名，标注各服务方是否会用你的提示词训练及保留时长，并每日生成 data/models.json 及历史快照。评分由 scoring/score.js 实现，融合 Artificial Analysis 基准与 LM Arena 评分，可通过 npm 修改权重重算并提交 PR。模型 id 为 OpenRouter id，可在 OpenAI SDK、LiteLLM 及多种编码工具中直接使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日自动重算排名，data/models.json 为结构化数据并提供历史快照
- 标注各免费端点服务方的数据使用政策与提示词保留时长
- 评分方法为可读可重跑的 score.js，权重可修改并提交 PR
- 列出多家服务商的免费额度、base_url 与限制条款

## 适用场景

- 查找当前可用的免费 LLM API 及其限制
- 选模型前确认服务方是否会用我的提示词训练
- 在自己的脚本或编码工具中直接接入免费模型 id

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # 🆓 Free AI Models — every free LLM API, ranked daily
> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 274 --> 326
    line [278, 280, 281, 285, 288, 290, 294, 296, 298, 301, 300, 304, 307, 308, 312, 315, 316, 317, 318, 320, 322]
```

2026-11-19 278 → 2026-12-18 322（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d19d7a367f92` · [字段定义](../../DATASET.md)*
