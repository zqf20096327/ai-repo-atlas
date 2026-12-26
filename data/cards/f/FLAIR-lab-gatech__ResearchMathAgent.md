# FLAIR-lab-gatech/ResearchMathAgent

⭐ 39 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/FLAIR-lab-gatech/ResearchMathAgent) · 组织维护

**面向研究者的长程数学证明开发 Agent 框架**

RMA 是论文的官方代码发布，提供一个面向长程、研究级数学证明开发的 agentic 框架。核心机制是持久化、类型化的 research store（保存证明修订、未解决问题、会议计划、文献、评估等），由 Research Context Orchestrator 从 store 编译按操作定制的预算化上下文，调用局部操作（critic、solver、meeting、revision、evaluator）并写回结果。默认通过 Claude Code CLI 使用用户自己的 Claude 订阅运行，无需 API key，也可切换为按量计费的 Anthropic API。仓库不附带数据集，需自行注册问题或导入公开数据集。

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

- 持久化类型化 research store 与上下文编排器（orchestrator）机制
- 本地操作集：critic/solver/literature/meeting/revise/evaluator 等
- 支持 Lean 4 内核验证与 `rma reduce` 证明归约工具
- 测试套件完全离线运行，模型组件用确定性替身

## 适用场景

- 让 Agent 对自备的研究级数学问题做多轮证明开发
- 将公开数学问题集（如 Formal Conjectures）导入并用 rma 批量求解
- 用 Lean 4 内核对求解结果做形式化验证
- 离线运行测试与消融配置检查框架组件

## 场景标签

`Agent 框架` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An agentic framework for long-horizon, research-level proof development
> L29: Research Math Agents (RMA) is an agentic framework for long-horizon, research-level proof development. It keeps a p
> L37: Requires Python ≥ 3.10. RMA runs on **your own Claude subscription** through the Claude Code CLI by default — no AP

## 星数曲线

```mermaid
xychart-beta
    title "FLAIR-lab-gatech/ResearchMathAgent 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-12-23 39 → 2026-12-26 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `70fe1222c58f` · [字段定义](../../DATASET.md)*
