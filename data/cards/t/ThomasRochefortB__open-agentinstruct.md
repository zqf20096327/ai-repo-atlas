# ThomasRochefortB/open-agentinstruct

⭐ 30 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ThomasRochefortB/open-agentinstruct) · 个人维护

**为微调生成合成数据的 AgentInstruct 工作流复刻**

复刻 AgentInstruct 论文的开源工作流，从种子数据（任意 HF 数据集或用户提供的 PDF）经内容转换、指令生成、指令精炼三步生成合成训练数据，覆盖阅读理解、推理、代码、工具使用等 17 种任务。通过 OpenRouter 聊天模型驱动，可指定独立审查模型验证答案，输出审计 JSONL（验收/拒绝计数、token 与费用用量），并附带微调对比实验命令，报告 exact match 与 token F1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三步合成管线：内容转换→指令生成→指令精炼
- 实现论文全部 17 种任务，含工具调用的多轮消息输出
- 独立审查模型验证答案，审计 JSONL 记录用量与费用
- 命令行生成新技能工作流与微调对比实验

## 适用场景

- 从 PDF 种子文档批量生成微调训练数据
- 为自定义技能生成 agent 工作流配置
- 对合成数据做微调前后对比实验评估

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L6: `open-agentinstruct` uses OpenRouter chat models to generate synthetic data from seed data in three steps.
> L85: Set `OPENROUTER_API_KEY` in your environment or in a local `.env` file based on

## 星数曲线

```mermaid
xychart-beta
    title "ThomasRochefortB/open-agentinstruct 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-21"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-22 29 → 2026-12-21 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1aa0bc447c26` · [字段定义](../../DATASET.md)*
