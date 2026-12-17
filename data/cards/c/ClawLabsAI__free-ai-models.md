# ClawLabsAI/free-ai-models

⭐ 322 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 排名清单与 JSON 数据**

每日重新生成的免费 AI 模型（免费 LLM API）清单，按可复算的开放质量分排名（基准指数与 LM Arena 评分 55/45 混合，缺测时按家族或参数量估计并封顶）。每条记录提供评分依据、served_by、数据训练政策与保留期、上下文/输出上限、工具支持与停服日期，数据以 models.json 与每日快照发布，供 curl/JS/Python 直接读取；评分方法为可运行的 score.js，支持 fork 改权重后重建排名。维护方同时运营基于该排名的 ZeroLimitAI 托管路由。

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

- 每日自动重建排名，评分输入与快照全部公开可复算
- 标注各免费端点是否用你的 prompt 训练及保留时长
- models.json 提供稳定 URL，curl/jq/JS/Python 可直接消费
- 附 OpenRouter/Groq/Google AI Studio 等直连 base_url 与免费额度表

## 适用场景

- 为项目挑选当天评分最高的免费 LLM API
- 筛选不用于训练用户 prompt 的免费模型端点
- 用脚本定时读取 models.json 跟踪模型可用性与配额

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L179: The whole method is `scoring/score.js` (pure: no network,

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 271 --> 324
    line [275, 278, 280, 281, 285, 288, 290, 294, 296, 298, 301, 300, 304, 307, 308, 312, 315, 316, 317, 318, 320]
```

2026-11-18 275 → 2026-12-17 320（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a6f2988d0f1a` · [字段定义](../../DATASET.md)*
