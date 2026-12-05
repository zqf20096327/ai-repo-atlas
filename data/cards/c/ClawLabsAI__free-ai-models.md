# ClawLabsAI/free-ai-models

⭐ 307 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**为开发者提供每日更新的免费 LLM API 排名与数据文件**

每日重建的免费 LLM API 清单：按公开基准指数与 LM Arena 评分以 55/45 加权计算 0-100 分，无实测数据的模型按家族继承或规模估算并封顶；每行标注实际服务方是否会用提示词训练及保留时长。data/models.json 提供稳定 URL 与完整字段说明，历史快照存于 data/history。评分方法为 scoring/score.js 纯函数，可 clone 后用 npm 重跑、改权重并提交 PR。附各提供方免费层限流与数据政策对比表，另维护者提供基于该排名的 OpenAI 兼容路由服务 ZeroLimitAI。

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

- 每日自动重建的免费模型排名，评分脚本可读可重跑
- 逐行标注服务方的提示词训练与数据保留政策
- data/models.json 稳定 URL，附 curl/jq、JS、Python 消费示例
- OpenRouter、Groq、Google AI Studio 等免费层限流与数据政策对比表

## 适用场景

- 挑选支持工具调用且声明不训练提示词的免费模型
- 在自己的代码里直接读取 models.json 获取今日排名
- 查看各免费端点当前限流与数据使用条款再决定调用哪里

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L175: The whole method is `scoring/score.js` (pure: no network,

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `85a392ee41cc` · [字段定义](../../DATASET.md)*
