# ClawLabsAI/free-ai-models

⭐ 316 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**面向 API 使用者的免费 LLM 每日榜单与数据集**

每日更新的免费 LLM API 清单：按可复现的公开评分（Artificial Analysis 基准与 LM Arena 评分加权）排序，标注每个免费端点的数据使用政策、上下文窗口、工具调用能力与实时可用状态。核心产出为 data/models.json 结构化数据，每日快照存于 data/history/，评分方法为可读可改的 score.js，接受权重修改的 PR。README 另附各提供方免费额度与 base_url 对照表。MIT 许可，无需 key 即可读取。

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

- 每日重算的开放评分（基准+Arena 55/45 混合，无测量时打折或继承）
- 标注每个免费端点是否可用提示词训练及保留时长
- data/models.json 结构化输出与每日历史快照
- 模型 id 为 OpenRouter id，可直接用于 OpenAI SDK、LiteLLM、Cline 等工具

## 适用场景

- 挑选免费 LLM API 时先看数据使用政策
- 程序化读取 JSON 获取当前排名最高的可用模型
- 在编码工具中配置免费模型 id

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L176: The whole method is `scoring/score.js` (pure: no network,

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 21 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 263 --> 320
    line [267, 269, 272, 275, 278, 280, 281, 285, 288, 290, 294, 296, 298, 301, 300, 304, 307, 308, 312, 315, 316]
```

2026-11-14 267 → 2026-12-13 316（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6987161f7b34` · [字段定义](../../DATASET.md)*
