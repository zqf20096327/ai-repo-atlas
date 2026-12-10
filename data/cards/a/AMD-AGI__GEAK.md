# AMD-AGI/GEAK

⭐ 224 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/AMD-AGI/GEAK) · 组织维护

**AMD GPU 内核与模型推理吞吐的自动优化 Agent**

GEAK 是一个自主优化 Agent 系统，针对 AMD Instinct/Radeon GPU 自动寻找瓶颈、生成并调优内核（Triton、HIP、FlyDSL、TileLang 等路径），并在真实系统上验证加速。它由 Claude Code 驱动、以确定性 JS Workflow 编排，提供两个工作流：面向整模型 sglang/vLLM 服务吞吐的 e2e_workflow 和面向单内核延迟的 kernel_workflow，带演化搜索（GEAK-EVO，默认关闭）与预算控制的多轮迭代。使用需自备 AMD GPU、ROCm 6+ 与内核工具链环境，GEAK 本身不安装这些依赖。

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

- e2e_workflow 优化整模型 sglang/vLLM 服务吞吐，按 Amdahl 定律分诊热点内核
- kernel_workflow 以 Director→TechLead→工程师多级 Agent 结构优化单内核，每个补丁独立验证
- 确定性 JS Workflow 编排，LLM Agent 仅用于判断类任务，保证可复现
- 支持多机 TP 组、AgentX trace 回放评测与 GPU 串行锁批量跑多内核

## 适用场景

- 提升自有 LLM 在 AMD GPU 上的推理服务吞吐
- 自动优化单个 Triton/HIP 内核的延迟
- 为 AgentX 类提交做 trace 回放式调优与评测

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L7: GEAK is an autonomous optimization agent that makes AMD GPUs run faster, automatically. Built as a
> L20: Claude Code and orchestrated by deterministic JS Workflows. It ships two workflows, each for a different scenario:
> L39: - An **AMD Instinct MI GPU** (CDNA, e.g. gfx942 / gfx950), an **RDNA3.5 part** (gfx1151), a **Radeon AI PRO R9700**

## 星数曲线

```mermaid
xychart-beta
    title "AMD-AGI/GEAK 星数(近 15 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 199 --> 226
    line [201, 204, 205, 207, 209, 212, 213, 214, 215, 218, 219, 220, 222, 223, 224]
```

2026-11-11 201 → 2026-12-10 224（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `8ed040cdadb2` · [字段定义](../../DATASET.md)*
