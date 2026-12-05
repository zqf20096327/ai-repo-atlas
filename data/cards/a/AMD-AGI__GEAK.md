# AMD-AGI/GEAK

⭐ 220 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/AMD-AGI/GEAK) · 组织维护

**AMD GPU 内核与 LLM 推理服务的自动化优化 Agent**

GEAK 是一个多 Agent 内核优化系统，由 Claude Code 驱动、确定性 JS 工作流编排，并带可演化的知识库。提供两个工作流：e2e_workflow 优化整个 LLM 在 sglang/vLLM 上的服务吞吐（含剖析、热点分诊、内核调优与可回滚 overlay）；kernel_workflow 优化单个 AMD GPU 内核（Triton/HIP/CK/FlyDSL 等路径），另含默认关闭的 GEAK-EVO 进化搜索。要求 AMD Instinct/Radeon GPU 与 ROCm 6+，且不安装内核工具链，需自建基线环境。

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

- 两个工作流：整机服务吞吐优化（e2e）与单内核优化（kernel）
- 跨 Triton、FlyDSL、TileLang、HIP 等路径生成并调优内核
- 确定性 JS 编排控制流，LLM 仅负责判断类任务
- 支持 Claude Code 与 OpenAI codex CLI 两种 Agent 后端

## 适用场景

- 提升 LLM 在 vLLM/sglang 上的服务吞吐
- 优化单个 AMD GPU 算子的时延
- 批量并行优化多个内核并隔离 GPU 分配
- 回放 AgentX 请求轨迹做交互性导向调优

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: GEAK is an autonomous optimization agent that makes AMD GPUs run faster, automatically. Built as a
> L20: Claude Code and orchestrated by deterministic JS Workflows. It ships two workflows, each for a different scenario:
> L201: Control flow — the budget loop, fan-out, verification, and stop conditions — is **deterministic JS** in

## 星数曲线

```mermaid
xychart-beta
    title "AMD-AGI/GEAK 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 191 --> 222
    line [197, 193, 199, 201, 204, 205, 207, 209, 212, 213, 214, 215, 218, 219, 220]
```

2026-11-02 197 → 2026-12-05 220（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `f60462de51bc` · [字段定义](../../DATASET.md)*
