# EvoScientist/EvoScientist

⭐ 5,075 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/EvoScientist/EvoScientist) · [官网](https://EvoScientist.ai/) · 组织维护 · 中文 README

**自我进化的 AI 科研代理：规划实验、查文献、写代码、出报告**

开源的自我进化科研助手：用户给定研究问题后，内置规划、研究、编码、调试、数据分析与写作等多专家 Agent 分工执行，通过持久记忆与会话间沉淀的可复用技能实现跨会话改进，支持 /goal 与 --rubric 设置验收标准并由独立评分器核验输出。产品形态覆盖桌面应用（Windows/macOS）、WebUI、TUI、CLI、消息频道与无头 JSONL 接口，提供 Python SDK。沙箱与命令审批机制控制 shell 执行风险。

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

- 多 Agent 科研分工：规划、研究、编码、调试、数据分析、写作
- 会话经验自动沉淀为知识图谱与待审技能（/autoskills）
- 目标与评分机制：独立 grader 按验收标准驱动修订
- 多形态接入：桌面应用、WebUI、TUI、消息频道、cron 定时与 Python SDK

## 适用场景

- 给一个研究课题，让代理规划并执行实验流程
- 定期定时汇总新 arXiv 论文到记忆文件
- 通过 Telegram/Slack/飞书等频道共享代理会话

## 场景标签

`多智能体` `科研工具` `数据分析` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L21: **EvoScientist is an open-source, self-evolving AI research buddy.** Give it a research problem and it plans experi
> L70: - **Multi-Agent Research Team:** Built-in planning, research, coding, debugging, data-analysis, and writing special
> L73: - **Every Surface, One Backend:** Desktop app, browser WebUI (`--ui webui`), Textual TUI, classic CLI, messaging ch

## 星数曲线

```mermaid
xychart-beta
    title "EvoScientist/EvoScientist 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5056 --> 5181
    line [5116, 5131, 5137, 5138, 5141, 5148, 5154, 5155, 5158, 5159, 5164, 5168, 5170, 5169, 5171, 5170, 5097, 5096, 5097, 5066, 5067, 5069, 5068, 5069, 5072, 5075]
```

2026-11-27 5,116 → 2026-12-26 5,075（-41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c5e0c8789823` · [字段定义](../../DATASET.md)*
