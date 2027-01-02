# microsoft/AutoSaddler

⭐ 289 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/microsoft/AutoSaddler) · 组织维护

**从执行轨迹自动优化 LLM agent harness 的工具**

微软发布的 Python 研究工具：通过诊断 agent 执行轨迹，对 harness 的提示词、工具定义与实现、中间件钩子施加结构化补丁，并在开发集上验证筛选可泛化的更新。优化以离线小批量学习形式进行，含 Diagnosis-Patch、Reflection、Evolution 三类会话及 EvoDAG 演化机制，运行状态可恢复且事件记录不可变。V3 提供三种方法配方（AutoSaddler/ActiveSaddler/ParetoSaddler），通过场景插件适配 GAIA2、ClawMark、Terminal-Bench 2.0 基准。需 Python 3.12-3.14、uv 与 Git，完整运行产生 provider 费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全 harness 优化：搜索提示词、工具、中间件与 agent 循环逻辑
- V3 三种方法配方：基线、课程学习（ActiveSaddler）、质量-成本 Pareto 优化（ParetoSaddler）
- 可复现运行：run ID 复用需所有输入字节一致，事件日志可恢复中断
- 支持 fake provider、Claude Agent SDK、GitHub Copilot SDK、Codex CLI 传输

## 适用场景

- 对 agent harness 在 GAIA2、Terminal-Bench 等基准上做自动化优化实验
- 复现论文中的 harness 优化流程并扩展新的场景插件
- 在质量与成本之间权衡选择 harness 候选版本

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L8: **AutoSaddler automatically improves LLM-agent harnesses by diagnosing execution traces, applying structured updates
> L96: - **V3 (current):** separates the optimization method (AutoSaddler, ActiveSaddler, or ParetoSaddler) from
> L145: can use the built-in fake provider, Anthropic Claude Agent SDK, GitHub Copilot SDK, or Codex CLI transport.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/AutoSaddler 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 264 --> 291
    line [266, 289, 289]
```

2026-12-31 266 → 2027-01-02 289（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `405beda6ee35` · [字段定义](../../DATASET.md)*
