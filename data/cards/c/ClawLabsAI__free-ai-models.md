# ClawLabsAI/free-ai-models

⭐ 308 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 清单：带质量评分与数据政策标注**

一份每日自动更新的免费 AI 模型（免费 LLM API）清单：按开源评分脚本（结合 Artificial Analysis 基准与 LM Arena 评分，55/45 混合，缺失时按家族/规模折算）每日排序 14 个免费聊天模型，并标注每个免费端点由谁提供、是否可能用你的提示词做训练、保留时长、上下文/输出上限与当日可用状态。数据以 models.json 发布，附每日快照与历史存档，无需 API key 即可读取；评分方法为可读可重跑的纯函数脚本，可改权重重算并提交 PR。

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

- 按公开基准与 LM Arena 评分每日重算的开源排名，方法文件可读可重跑
- 标注每个免费端点的数据政策：是否训练你的提示词、保留时长
- data/models.json 每日重新生成并保留每日快照，可用 curl/jq/Python 直接读取
- id 采用 OpenRouter id，可在 OpenAI SDK、LiteLLM 及 Cline/Aider 等编码工具中直接使用

## 适用场景

- 为个人项目挑选免费 LLM API，并避开可能训练用户提示词的服务商
- 在应用中用脚本读取 models.json 自动选择当天最佳免费模型
- 核实某免费端点是否允许工具调用、支持的输入模态与上下文长度

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L178: The whole method is `scoring/score.js` (pure: no network,

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 228 --> 315
    line [235, 260, 262, 263, 264, 266, 267, 269, 272, 275, 278, 280, 281, 285, 288, 290, 294, 296, 298, 301, 300, 304, 307, 308, 308]
```

2026-11-07 235 → 2026-12-07 308（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `26ee6d92a356` · [字段定义](../../DATASET.md)*
