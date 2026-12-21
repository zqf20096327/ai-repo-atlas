# ClawLabsAI/free-ai-models

⭐ 324 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 排名清单，附质量评分与数据政策**

一份每日更新的免费 AI 模型（免费 LLM API）清单：按公开可复算的开放评分排序，评分混合 Artificial Analysis 基准指数与 LM Arena 评分（55/45 加权，缺一打 92 折，无测量则按家族/参数量估计并封顶）。每行标注托管方是否可能用用户提示词训练及保留时长，数据以 models.json 形式每日再生成并保留每日快照。模型 id 采用 OpenRouter 格式，可在 OpenAI SDK、LiteLLM 及 Cline 等编码工具中直接使用。维护方另运营 ZeroLimitAI 路由服务，其健康检查提供实时可用状态列。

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

- 评分方法为可读可复算的纯函数脚本（scoring/score.js），每日排名可从快照重算
- 每条模型标注托管方数据政策：是否用提示词训练、保留时长
- data/models.json 每日再生成，data/history/ 保留每日快照
- OpenRouter 格式 id 可直接用于 OpenAI SDK、LiteLLM、Cline、Aider 等工具

## 适用场景

- 为项目挑选当前可用的免费 LLM API 并规避训练用提示词的托管方
- 程序化读取 models.json 做模型选型与自动化
- 在 OpenRouter 等免费额度内控制成本接入语言模型

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L32: ## Free models (auto-updated daily)

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 22 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 277 --> 328
    line [281, 285, 288, 290, 294, 296, 298, 301, 300, 304, 307, 308, 312, 315, 316, 317, 318, 320, 322, 323, 324, 324]
```

2026-11-22 281 → 2026-12-21 324（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6d0d3288fe20` · [字段定义](../../DATASET.md)*
