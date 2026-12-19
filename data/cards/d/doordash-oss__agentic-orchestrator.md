# doordash-oss/agentic-orchestrator

⭐ 145 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/doordash-oss/agentic-orchestrator) · 组织维护

**把一个功能需求变成受监督的 AI 编码工作流的编排器**

DoorDash 开源的 AI 开发工作流编排器：工程师描述功能后，系统依次执行需求澄清、代码库研究、设计、路线图与阶段规划、实现、验证、评审与 PR 发布，每个阶段产出结构化工件供后续阶段读取。桌面应用为主界面，本地服务器与 CLI 为 agentico；每个功能使用隔离的 worktree 与分支，可并行运行多个工作流，在关键决策点设置人工检查门。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Medium/Large/Moonshot 三档流水线，Large/Moonshot 含 inquiry、research、design 前置阶段
- 每个功能隔离 worktree/branch/session/artifact，支持并行多工作流
- Phase/Provider/模型按阶段可配置并可运行时切换，用 --providers 限定已装 CLI
- Final Review 评审员逐个重试机制与迭代上限控制

## 适用场景

- 一次描述大型功能，由编排器分阶段推进到可评审 PR
- 并行监督多个功能的 AI 实现工作流
- 为高风险改动增加安全/性能/测试计划校验门

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Agentic Orchestrator is an AI development workflow orchestrator that turns any engineer into a force multiplier. Des
> L20: - **Provider orchestration is explicit** — One provider is enough to run the whole workflow; add more to split the 

## 星数曲线

```mermaid
xychart-beta
    title "doordash-oss/agentic-orchestrator 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 130 --> 146
    line [131, 132, 133, 134, 135, 136, 138, 139, 140, 141, 142, 143, 144, 145, 145]
```

2026-11-20 131 → 2026-12-19 145（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1dbe7cd7b959` · [字段定义](../../DATASET.md)*
