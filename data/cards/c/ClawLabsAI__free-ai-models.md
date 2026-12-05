# ClawLabsAI/free-ai-models

⭐ 307 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**免费 LLM API 每日榜单：按质量排序并标注数据用途**

每日更新的免费 AI 模型清单（当前 13 个免费聊天模型），按仓库内开源评分脚本排名；评分结合 Artificial Analysis 基准指数与 LM Arena 评分，未测量模型按家族或参数量折算。每行标注服务方是否可能用你的提示词训练及保留时长，数据以 models.json 发布并保留每日快照，可用 jq/JS/Python 读取；评分方法为纯函数，可克隆后修改权重重跑。维护方另提供基于同一排名的 ZeroLimitAI 路由端点。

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

- 开源评分方法（scoring/score.js 纯函数）可修改权重重跑
- 每行标注服务方数据政策：是否训练、保留时长
- data/models.json 每日再生并保留历史快照，含 JSON 字段文档
- ids 为 OpenRouter 格式，可直接用于 OpenAI SDK/LiteLLM/Cline 等工具

## 适用场景

- 为项目挑选免费 LLM 时查看质量排名与免费额度限制
- 发送客户数据前确认免费端点是否会用提示词训练
- 以 JSON 数据源程序化获取当日最佳免费模型 id

## 场景标签

`精选清单` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L177: The whole method is `scoring/score.js` (pure: no network,

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 24 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 228 --> 314
    line [251, 235, 260, 262, 263, 264, 266, 267, 269, 272, 275, 278, 280, 281, 285, 288, 290, 294, 296, 298, 301, 300, 304, 307]
```

2026-11-02 251 → 2026-12-05 307（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c489faf1deef` · [字段定义](../../DATASET.md)*
