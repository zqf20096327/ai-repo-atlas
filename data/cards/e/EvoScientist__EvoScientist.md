# EvoScientist/EvoScientist

⭐ 5,168 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/EvoScientist/EvoScientist) · [官网](https://EvoScientist.ai/) · 组织维护 · 中文 README

**自进化多智能体 AI 科研助手：规划实验、检索文献、写码分析**

基于 LangChain/DeepAgents 构建的开源科研智能体：输入研究问题后由规划、检索、编码、调试、数据分析、写作等多个专职 agent 协作完成实验设计、文献检索、代码编写调试、数据分析与报告撰写；通过持久记忆与会话间沉淀的技能实现跨会话改进，支持 /goal 与 /rubric 设定验收标准并由独立评分环节驱动修订。提供桌面应用、WebUI、TUI、CLI、消息渠道与定时任务等多种入口，shell 命令默认需人工确认。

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

- 多智能体研究团队（规划/检索/编码/调试/数据分析/写作）与可安装专家技能
- 会话经验自动沉淀为知识图谱与可复用技能（/autoskills）
- 目标与评分机制：/goal + --rubric 由独立 grader 校验并驱动修订
- 桌面/WebUI/TUI/CLI/Telegram/Slack/飞书等多入口共用一套后端

## 适用场景

- 让 AI 代为完成文献综述与 arXiv 论文跟踪
- 自动化科研数据处理与代码调试流程
- 按评分标准自动修订实验报告
- 通过 Telegram/飞书等渠道远程使用研究智能体

## 场景标签

`多智能体` `数据分析` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L21: **EvoScientist is an open-source, self-evolving AI research buddy.** Give it a research problem and it plans experi
> L70: - **Multi-Agent Research Team:** Built-in planning, research, coding, debugging, data-analysis, and writing special
> L73: - **Every Surface, One Backend:** Desktop app, browser WebUI (`--ui webui`), Textual TUI, classic CLI, messaging ch

## 星数曲线

```mermaid
xychart-beta
    title "EvoScientist/EvoScientist 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4941 --> 5188
    line [4961, 4965, 4976, 4982, 4997, 5014, 5032, 5034, 5040, 5052, 5061, 5076, 5106, 5116, 5131, 5137, 5138, 5141, 5148, 5154, 5155, 5158, 5159, 5164, 5168, 5168]
```

2026-11-12 4,961 → 2026-12-11 5,168（+207）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `e7b7c4fb212a` · [字段定义](../../DATASET.md)*
