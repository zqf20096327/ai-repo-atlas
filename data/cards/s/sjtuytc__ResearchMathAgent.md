# sjtuytc/ResearchMathAgent

⭐ 39 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/sjtuytc/ResearchMathAgent) · 组织维护 · 中文 README

**面向长程研究级数学证明开发的 agent 框架**

官方论文代码发布（ICLR 2027）。RMA 围绕一个持久的类型化研究存储（证明修订、未决问题、会议计划、文献、概念、历史、评估七类工件）构建，由 Research Context Orchestrator 按操作编译带预算的上下文，调用 critic/solver/meeting/revision/evaluator 等局部操作并回写结果，使跨轮次的状态得以保留。默认经 Claude Code CLI 运行在用户自己的 Claude 订阅上，无需 API key；也支持按量计费的 Anthropic API。仓库不附带数据集，需自行注册或导入公开题集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久类型化研究存储 S=(Π,I,M,L,K,H,E) 跨轮保留证明修订、问题、文献与评估
- Research Context Orchestrator 按操作编译带预算的上下文，仅暴露任务相关状态
- 支持 Lean 4 kernel 验证与 rma reduce 证明约简工具
- 提供离线确定性测试套件与消融矩阵（rma ablate-matrix）

## 适用场景

- 对研究级开放数学问题做多轮证明开发与修订
- 用 Lean 4 kernel 验证形式化猜想的目标
- 导入 Erdős Problems、Formal Conjectures 等公开题集批量求解

## 场景标签

`Agent 框架` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L29: Research Math Agents (RMA) is an agentic framework for long-horizon, research-level proof development. It keeps a p
> L37: Requires Python ≥ 3.10. RMA runs on **your own Claude subscription** through the Claude Code CLI by default — no AP

## 星数曲线

```mermaid
xychart-beta
    title "sjtuytc/ResearchMathAgent 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-12-02", "2026-12-22"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 39]
```

2026-11-23 37 → 2026-12-22 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `94eccd0b6a27` · [字段定义](../../DATASET.md)*
