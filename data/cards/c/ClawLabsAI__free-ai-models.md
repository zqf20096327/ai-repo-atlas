# ClawLabsAI/free-ai-models

⭐ 330 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 清单：按质量评分排名并标注数据用途**

收录当前可用的免费 AI 模型（免费 LLM API），每日由仓库内的评分脚本重新排名；评分基于公开 benchmark 指数与 LM Arena 评分的混合公式（55/45），无测量数据时按模型家族或参数规模折算。每行标注服务方是否可能用用户 prompt 训练、保留时长、上下文窗口、是否支持工具调用及当日可用状态。数据以 models.json 输出并保留每日快照，可用 curl/jq/Python 读取。附各免费服务商的 base URL、限额与条款对照表。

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

- models.json 每日再生，含评分输入与每日快照，可直接以 JSON 读取
- 标注每个免费端点的服务方数据政策（是否用 prompt 训练、保留时长）
- 评分方法为可读可重跑的纯函数脚本，权重可自行修改后提交
- 附 OpenRouter/Groq/Google AI Studio 等服务商的限额与条款对照表

## 适用场景

- 为项目挑选当前可用的免费 LLM API 并比较限额与数据政策
- 以 JSON 数据方式在脚本中自动选取当日最佳免费模型
- 避免把客户数据发给会用 prompt 训练的服务方

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L34: > Last updated: **Tue, 22 Dec 2026 11:08:26 UTC** · 15 free chat models · ranked by the open score in this repo · f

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4441a1784ee7` · [字段定义](../../DATASET.md)*
