# mickyarun/glideship

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/mickyarun/glideship) · [官网](https://glideship.ai/) · 个人维护

**自托管 Jira 替代：12 个 AI agent 跑软件开发全流程**

面向 AI-native 软件团队的自托管项目管理平台，以 Agent-Driven Development 流程替代 sprint/scrum 仪式：12 个专职 agent 覆盖分诊、规格撰写、技术计划、测试生成、回顾等环节，各阶段设人工审批门。机制上以单一 BUD 文档贯穿功能全生命周期，AI-PERT+蒙特卡洛给出交付日期预测，tree-sitter 代码图谱做多仓库分析，开发者按上线成果获 XP。推理后端可选 Claude Code、GitHub Copilot、OpenAI Codex 或本地 Ollama。提供 HR/Sales 的 People 工作区（请假、员工档案）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个专职 agent 覆盖 intake→spec→开发→测试→部署→回顾全生命周期
- AI-PERT + 10,000 次蒙特卡洛模拟输出 P50/P70/P85 交付日期预测
- tree-sitter 多仓库代码图谱与向量检索支撑重复检查与影响面查询
- 推理后端可按组织自选，含本地 Ollama，数据面留在自有硬件

## 适用场景

- 替代 Jira/scrum 流程管理功能从需求到上线的全周期
- 用 AI 自动生成规格、技术计划与测试用例并由人工审批
- 本地部署且推理不出内网的安全要求场景
- HR 与销售在同一平台管理请假与员工档案

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **Glideship** replaces sprint, scrum, and Jira ceremony with **Agent-Driven Development (ADD)** — twelve specialise
> L58: |🎯 **Predictions, not poker**|AI-PERT + 10,000 Monte Carlo simulations give P50/P70/P85 delivery dates per phase — 
> L148: ## The Twelve Agents

## 星数曲线

```mermaid
xychart-beta
    title "mickyarun/glideship 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-12-02 29 → 2026-12-31 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `02837948efb0` · [字段定义](../../DATASET.md)*
