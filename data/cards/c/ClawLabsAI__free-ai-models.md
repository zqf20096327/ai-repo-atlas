# ClawLabsAI/free-ai-models

⭐ 333 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 排名清单，附 OpenRouter 数据字段**

以仓库形式维护的免费 AI 模型清单：每日重新生成 data/models.json 与历史快照，对 15 个免费聊天模型按公开评分排序（Artificial Analysis 指数与 LM Arena 评分按 55/45 混合，缺失时按家族/规模估算并封顶）。每行标注服务方是否可能用用户提示词训练及其保留时长、上下文窗口、工具调用、模态与退役日期，另附 Groq、Google AI Studio、Cloudflare、Cerebras 等免费额度表。评分方法为可读可重跑的 score.js，无 key 即可读取，仅采集官方公开 API。MIT 许可。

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

- 每日重生成 data/models.json，含每日快照与评分全部输入
- 标注每个免费端点服务方的训练/保留政策与退役日期
- 评分方法为无网络、无时钟的 score.js，可改权重重跑并提 PR
- id 采用 OpenRouter id，可直接用于 OpenAI SDK、LiteLLM 等工具

## 适用场景

- 查找当前可用的免费 LLM API 及其额度限制
- 发送客户数据前核对服务方是否会用提示词训练
- 基于 models.json 编程筛选支持工具且不训练的模型

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L34: > Last updated: **Wed, 23 Dec 2026 11:15:15 UTC** · 15 free chat models · ranked by the open score in this repo · f

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 284 --> 334
    line [288, 290, 294, 296, 298, 301, 300, 304, 307, 308, 312, 315, 316, 317, 318, 320, 322, 323, 324, 325, 329, 330]
```

2026-11-25 288 → 2026-12-24 330（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cc025017e476` · [字段定义](../../DATASET.md)*
