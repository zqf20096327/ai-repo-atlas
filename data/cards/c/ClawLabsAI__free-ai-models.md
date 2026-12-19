# ClawLabsAI/free-ai-models

⭐ 323 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 排名清单，附数据政策标注**

以 JSON 数据为核心的每日更新清单，收录当前可用的免费 LLM API 并按可复算的公开评分排序；评分由 benchmark 指数与 LM Arena 评级按可读脚本（scoring/score.js）混合计算，无测量时按家族继承或规模先验打折。每行标注托管方是否可能用提示词训练、保留时长、上下文、工具支持与当日可用状态，数据存于 data/models.json 并保留每日快照。维护方同时运营基于同一排名的 ZeroLimitAI 路由服务。MIT 许可，npm 构建与测试。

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

- data/models.json 每日再生，含每日快照可复算任意一天排名
- 标注每条免费端点的提示词训练政策与保留时长
- 评分脚本公开且可运行（npm test / npm run update）
- 模型 id 为 OpenRouter id，可直接用于 OpenAI SDK、LiteLLM、Cline 等工具

## 适用场景

- 选免费 LLM API 前查看质量排名与数据使用政策
- 用脚本直接消费 JSON 数据做自动化选型
- 检查某个免费端点当天是否在正常回答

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
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 276 --> 327
    line [280, 281, 285, 288, 290, 294, 296, 298, 301, 300, 304, 307, 308, 312, 315, 316, 317, 318, 320, 322, 323]
```

2026-11-20 280 → 2026-12-19 323（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bd03b2ca7bc7` · [字段定义](../../DATASET.md)*
