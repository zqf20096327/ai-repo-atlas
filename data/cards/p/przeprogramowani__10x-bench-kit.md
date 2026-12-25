# przeprogramowani/10x-bench-kit

⭐ 68 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/przeprogramowani/10x-bench-kit) · [官网](https://10xbench.ai) · 组织维护

**给企业团队搭建自有编码 AI Agent 基准的模板工具**

一个用于构建公司自有 AI 编码 Agent 基准的模板仓库：通过 10xCLI 创建基准实例，借助 AI 编码工具中的技能定义代表性任务、运行测量并产出选型结论。任务从真实合并 PR 中挖掘生成，试验在四种 agent CLI（OpenCode、Claude Code、Codex CLI、Antigravity）中容器化运行，测量质量、成本与执行时间，经配置的 judge 模型评分后输出通过率、单位成本与 HTML 报告。本地优先运行，需容器引擎、Node.js 与模型 API key 或订阅登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从最近一季合并 PR 自动提出 3–5 个基准任务候选
- 同一模型在不同 CLI 中作为独立参赛者测量
- 测量质量、成本与执行时间，不可定价的模型在花费前被拒绝
- 三种技能工作流：创建任务、评估、分析，输出单页 HTML 结论

## 适用场景

- 为公司代码库建立可复用的模型评测基准
- 决定各类工作（bugfix/功能/重构）分别用哪个模型
- 把历史 PR 转化为带隐藏测试的评测任务

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A template for your company's AI agent benchmark. Create an instance
> L6: build them, measure models, and decide which model to use for each
> L14: Trials run in one of four agent CLIs ("harnesses"), each at a pinned
> L158: The whole workflow is three skills, plus **bench-status** as the entry

## 星数曲线

```mermaid
xychart-beta
    title "przeprogramowani/10x-bench-kit 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 57 --> 69
    line [58, 59, 60, 61, 62, 63, 64, 65, 66, 65, 66, 67, 68]
```

2026-11-26 58 → 2026-12-25 68（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `93a30a581a82` · [字段定义](../../DATASET.md)*
