# EvoScientist/EvoScientist

⭐ 5,097 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/EvoScientist/EvoScientist) · [官网](https://EvoScientist.ai/) · 组织维护 · 中文 README

**自我演进的 AI 科研 Agent：自动做实验、查文献、写代码出报告**

开源的自演进科研助理系统：输入研究问题后自动规划实验、检索文献、编写并调试代码、分析数据、起草报告，并通过持久记忆与可复用技能跨会话改进。内置规划、研究、编码、调试、数据分析、写作多 Agent 分工，支持 /goal 与 rubric 验收标准由独立评分器核验。基于 LangChain DeepAgents 框架构建，提供桌面应用、WebUI、TUI、CLI 及消息渠道等多种交互面，人工在环审批敏感操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 科研分工：规划/研究/编码/调试/数据分析/写作
- 自演进记忆与 AutoSkills：会话经验沉淀为知识图谱并提议可复用技能
- 目标与评分机制：/goal 与 --rubric 驱动独立评分器自动修订
- 多交互面：桌面应用、WebUI、TUI、CLI、Telegram/Slack/飞书等渠道与 cron 定时

## 适用场景

- 把一个研究问题交给 Agent 自动完成文献调研与实验代码
- 定时任务自动总结新 arXiv 论文并保存到记忆库
- 通过 Telegram/飞书等消息渠道与科研 Agent 会话
- 用 rubric 让 Agent 按验收标准自动迭代产出报告

## 场景标签

`科研工具` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L21: **EvoScientist is an open-source, self-evolving AI research buddy.** Give it a research problem and it plans experi
> L70: - **Multi-Agent Research Team:** Built-in planning, research, coding, debugging, data-analysis, and writing special
> L74: - **Any Provider or Subscription:** Anthropic, OpenAI, Google, OpenRouter, DeepSeek, MiniMax, NVIDIA, Ollama, custo

## 星数曲线

```mermaid
xychart-beta
    title "EvoScientist/EvoScientist 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 4980 --> 5188
    line [4997, 5014, 5032, 5034, 5040, 5052, 5061, 5076, 5106, 5116, 5131, 5137, 5138, 5141, 5148, 5154, 5155, 5158, 5159, 5164, 5168, 5170, 5169, 5171, 5170, 5097]
```

2026-11-17 4,997 → 2026-12-16 5,097（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `6a37606b16ef` · [字段定义](../../DATASET.md)*
