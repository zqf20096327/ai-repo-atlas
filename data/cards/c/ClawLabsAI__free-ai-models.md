# ClawLabsAI/free-ai-models

⭐ 308 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 排名清单与开放评分数据**

收录当前可用的免费 AI 模型（免费 LLM API），每日由仓库内的开放评分脚本（scoring/score.js）按公开基准指数与 LM Arena 评分重排名次；每行记录实际服务方、是否可能用提示词训练、保留时长、上下文窗口与当日可用状态。数据以 models.json 形式每日再生成并保留每日快照，模型 id 为 OpenRouter id，可直接用于 OpenAI SDK、LiteLLM 及 Cline 等编码工具。评分权重可修改后本地重算并提交 PR。维护者另提供 ZeroLimitAI 路由服务，其健康检查用于 Today 列。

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

- 每日自动重算的开放评分，方法文件可读可重跑
- 标注每个免费端点的服务方数据使用政策与保留时长
- data/models.json 每日再生成并保留历史快照
- id 为 OpenRouter id，兼容 OpenAI SDK 与 LiteLLM/Cline 等工具

## 适用场景

- 挑选免费 LLM API 时查看排名与限额
- 在发送客户数据前确认服务方是否会用提示词训练
- 以 JSON 数据驱动自己的模型选择脚本
- 调整评分权重后重算排名并提交修改建议

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L178: The whole method is `scoring/score.js` (pure: no network,

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 24 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 228 --> 315
    line [235, 260, 262, 263, 264, 266, 267, 269, 272, 275, 278, 280, 281, 285, 288, 290, 294, 296, 298, 301, 300, 304, 307, 308]
```

2026-11-06 235 → 2026-12-06 308（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1e12b4fb7362` · [字段定义](../../DATASET.md)*
