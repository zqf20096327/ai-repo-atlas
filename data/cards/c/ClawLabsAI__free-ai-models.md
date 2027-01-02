# ClawLabsAI/free-ai-models

⭐ 348 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 排名清单，附质量评分与数据政策**

以仓库形式维护的免费 AI 模型（免费 LLM API）清单：每日由 GitHub Action 重新生成 data/models.json，按公开可复算的评分（Artificial Analysis 基准与 LM Arena 偏好按 55/45 混合，缺失时打折或继承家族估计）排序；每行标注托管方是否会用提示词训练、保留时长、上下文、工具支持与实时可用状态。数据以 JSON 提供稳定 URL，评分方法为纯函数可本地重跑，并附各家免费额度的接入表。MIT 许可，无需 key 即可读取。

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
- 每条记录标注托管方训练政策与提示词保留时长
- data/models.json 为结构化数据，保留每日历史快照
- id 与 OpenRouter 兼容，可直接用于 OpenAI SDK、LiteLLM 等工具

## 适用场景

- 为项目挑选当前可用且不训练用户提示词的免费模型
- 程序化读取 JSON 获取最新免费模型排名与配置字段
- 查看各服务商免费额度和 base_url 以直连接入
- 修改评分权重后重跑并提交排名结果

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L178: The whole method is `scoring/score.js` (pure: no network,

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 300 --> 352
    line [304, 307, 308, 312, 315, 316, 317, 318, 320, 322, 323, 324, 325, 329, 330, 333, 336, 338, 342, 345, 346, 348, 348]
```

2026-12-04 304 → 2027-01-02 348（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f15f5769c80b` · [字段定义](../../DATASET.md)*
