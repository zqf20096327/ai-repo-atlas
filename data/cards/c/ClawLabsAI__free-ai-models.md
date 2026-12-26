# ClawLabsAI/free-ai-models

⭐ 336 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 排名清单及数据接口**

该仓库每日汇总当前可用的免费 LLM API，用可读可复跑的评分脚本（scoring/score.js）按公开基准指数与 LM Arena 评分计算 0–100 分排名；每行标注实际服务方、是否可能用你的 prompt 训练及保留时长。数据以 data/models.json 提供，历史快照存于 data/history/，无需 API key 即可读取；附评分方法说明与各服务商免费额度/限制表。维护者另行提供托管路由服务 ZeroLimitAI。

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

- 每日重新生成的 data/models.json 与历史快照
- 可复跑的纯函数评分脚本与公开权重
- 标注每条免费端点的数据使用政策与保留时长
- id 兼容 OpenRouter，可直接用于 OpenAI SDK/LiteLLM 等工具

## 适用场景

- 挑选当前可用的免费 LLM API 并比较评分
- 筛选不会用我的 prompt 训练的免费端点
- 把免费模型 id 直接接入 Cline、Aider 等编码工具

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L180: The whole method is `scoring/score.js` (pure: no network,

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 290 --> 340
    line [294, 296, 298, 301, 300, 304, 307, 308, 312, 315, 316, 317, 318, 320, 322, 323, 324, 325, 329, 330, 333, 336]
```

2026-11-27 294 → 2026-12-26 336（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8fa19e250e5b` · [字段定义](../../DATASET.md)*
