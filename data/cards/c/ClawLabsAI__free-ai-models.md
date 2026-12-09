# ClawLabsAI/free-ai-models

⭐ 308 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 排名清单与数据接口**

每日更新的免费 AI 模型（免费 LLM API）清单，按可复现的开放质量分排序，由 score.js 混合 Artificial Analysis 基准指数与 LM Arena 评分计算，未测量模型按家族或参数量给折扣先验。每条记录标注实际服务方是否用提示词训练、保留时长、上下文窗口、工具支持与实时状态；data/models.json 每日再生成并留存历史快照，附 jq/JS/Python 消费示例。数据来源仅限公开官方 API，读取无需 key。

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

- 每日更新的免费 LLM 排名表（13 个聊天模型）
- 标注服务方数据政策：是否用提示词训练与保留时长
- models.json 结构化数据每日生成并留存历史快照
- 评分方法为纯函数脚本，可自行修改权重重跑

## 适用场景

- 挑选当前可用的免费 LLM API 用于项目
- 筛选不用提示词做训练的服务方保护客户数据
- 按 score 与工具支持字段程序化筛选模型

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L177: The whole method is `scoring/score.js` (pure: no network,

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 23 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09"]
    y-axis "stars" 258 --> 312
    line [262, 263, 264, 266, 267, 269, 272, 275, 278, 280, 281, 285, 288, 290, 294, 296, 298, 301, 300, 304, 307, 308, 308]
```

2026-11-10 262 → 2026-12-09 308（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `21d46f1eeb20` · [字段定义](../../DATASET.md)*
