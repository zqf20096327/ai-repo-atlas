# synheart-ai/sovittu

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/synheart-ai/sovittu) · [官网](https://pypi.org/project/sovittu/) · 个人维护

**从团队对话中提取决策与承诺并溯源记录的本地 CLI**

读取 Slack 导出或经 API 抓取的 Slack/GitHub/Linear/Notion 数据，用 LLM 提取决策、承诺、重开讨论等候选条目，并检索 PR/issue 等后续证据，生成本地 HTML 报告供人工逐条确认。流程包含渠道过滤、键控假名化、候选合并与确定性指标计算，模型只做发现不写数字。数据保留在本机，可完全本地运行；模型经用户自己的 API key 或本地推理调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Slack 消息提取决策/承诺/重开事件并逐条引用原文
- 键控假名化与泄漏检查后文本才送达所选模型，支持全本地运行
- sovittu review 人工确认后才生成最终报告
- 指标由确定性代码计算，每个数字可回溯到消息

## 适用场景

- 整理数月内团队在 Slack 中做出但散落各处的决定
- 追踪承诺是否有对应 PR/issue 等执行证据
- 本地离线运行避免对话内容离开本机
- 为下一次讨论准备待决策清单

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L21: Sovittu follows that history. It turns the Slack channels you choose into a source-linked record of decisions, comm
> L62: Your export stays on your machine. Sovittu sends message text only to the model provider you choose, using your own
> L104: 3. **Extract.** A model, helped by phrases like "we decided", "let's go with" and 👍 reactions, proposes decision a

## 星数曲线

```mermaid
xychart-beta
    title "synheart-ai/sovittu 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a60dd89b55d2` · [字段定义](../../DATASET.md)*
