# AMD-AGI/GEAK

⭐ 235 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/AMD-AGI/GEAK) · 组织维护

**面向 AMD GPU 的自动化内核优化多智能体系统**

GEAK 是 AMD 开源的自主优化 agent，通过多智能体系统与持续演化的知识库对 AMD GPU 内核做自动优化。提供两个工作流：e2e_workflow 优化整模型在 sglang/vLLM 上的服务吞吐，kernel_workflow 优化单个内核（Triton/HIP/CK/FlyDSL 等路径）；控制流为确定性 JS 工作流，LLM agent 仅负责判断类任务。由 Claude Code 驱动，也可在 codex CLI 上运行。要求 AMD Instinct/RDNA 系列 GPU 与 ROCm 6+，工具链需用户自建。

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

- e2e_workflow 与 kernel_workflow 两级递归优化架构
- 确定性 JS 工作流控制预算循环/验证/停止条件，LLM 仅做判断
- GEAK-EVO 可选进化搜索，从历史候选开启新方向
- MI300X 上 12 个 HIP 内核实测几何平均 3.68x（README 报告值）

## 适用场景

- 提升 LLM 在 AMD GPU 上 sglang/vLLM 部署的服务吞吐
- 自动优化单个 Triton/HIP 内核的延迟与加速比
- 批量并行优化多个内核并隔离 GPU 分配

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: GEAK is an autonomous optimization agent that makes AMD GPUs run faster, automatically. Built as a
> L11: improves its strategies over time. Point it at a single kernel or a live model-serving stack such as vLLM or
> L209: Control flow — the budget loop, fan-out, verification, and stop conditions — is **deterministic JS** in

## 星数曲线

```mermaid
xychart-beta
    title "AMD-AGI/GEAK 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 207 --> 237
    line [209, 212, 213, 214, 215, 218, 219, 220, 222, 223, 224, 225, 226, 229, 232, 233, 235, 235]
```

2026-11-20 209 → 2026-12-19 235（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f62814391b5a` · [字段定义](../../DATASET.md)*
