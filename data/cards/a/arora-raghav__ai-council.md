# arora-raghav/ai-council

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/arora-raghav/ai-council) · [官网](https://github.com/arora-raghav/ai-council#readme) · 个人维护

**多模型 AI 评议团 CLI：对决策与代码做盲评与唱反调审查**

基于 LangGraph 构建的命令行工具，将命题、权衡或代码快照发送给三个专家模型（Analyst、Critic、Practical）与一个 Coordinator，执行匿名轮转的盲评（每条评审必须指名弱点）、独立的 Devil's Advocate 压力测试，并做 SHA-256 行级引用校验。输出零 JavaScript 的静态 HTML 决策日志与 Markdown/JSON/SARIF 报告。评审者只读不可写文件或运行命令；--repo 不扫描代码库，仅快照显式列出的 --context 文件。支持多供应商后端、三档推理强度、断点续跑与 CI 门禁（--fail-on 退出码）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 盲评轮转评审：匿名化作者身份并轮换阅读顺序，强制每条评审附弱点
- SHA-256 快照行级引用校验，逐字节核对 path/行号/引文
- 输出零 JS 静态 HTML 决策日志，支持 report.json/SARIF 与 CI 集成
- fail-closed 续跑机制：run.lock 与原子 state.json 防止盲重试

## 适用场景

- 让多个模型互相评审架构决策或技术权衡
- 对代码快照做多模型审查并在 CI 中按严重度拦截合并
- 本地 Ollama 模型下运行评议流程避免 API 费用

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Bounded, read-only multi-model council to stress-test decisions, propositions, and code with blind rotated peer cr
> L11: Single LLMs often agree with whichever way you frame a question. AI Council sends any proposition, tradeoff, or cod

## 星数曲线

```mermaid
xychart-beta
    title "arora-raghav/ai-council 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4080ae0aae5b` · [字段定义](../../DATASET.md)*
