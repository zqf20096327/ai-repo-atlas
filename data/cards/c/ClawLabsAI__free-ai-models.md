# ClawLabsAI/free-ai-models

⭐ 320 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 清单：按质量排名并标注数据政策**

一个每日再生的免费 AI 模型（免费 LLM API）清单：以公开基准指数与 LM Arena 评分按可读可重跑的脚本计算 0–100 质量分并排名；每条记录标注提供方是否可能在用户提示词上训练、保留时长、上下文窗口、工具调用与模态支持。数据以 data/models.json 输出并每日存档快照，id 采用 OpenRouter 格式可直接用于 OpenAI SDK、LiteLLM 及 Cline 等编码工具；另附各提供方免费额度与限制的对照表。维护者另运营一个托管路由服务 ZeroLimitAI。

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

- 每日自动再生排名，data/models.json 与每日快照可编程读取
- 标注各免费端点的提示词训练政策与保留时长
- 评分方法为纯函数脚本，权重可修改并提交 PR
- 附 OpenRouter/Groq/Google AI Studio 等提供方免费额度对照表

## 适用场景

- 为项目挑选当前可用的免费 LLM API 并避开会训练提示词的提供方
- 以 JSON 数据驱动工具自动选择最优免费模型
- 查看各提供方免费额度和限制细节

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
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 268 --> 322
    line [272, 275, 278, 280, 281, 285, 288, 290, 294, 296, 298, 301, 300, 304, 307, 308, 312, 315, 316, 317, 318, 318]
```

2026-11-17 272 → 2026-12-16 318（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `f51c9a028a44` · [字段定义](../../DATASET.md)*
