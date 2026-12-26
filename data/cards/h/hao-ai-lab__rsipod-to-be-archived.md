# hao-ai-lab/rsipod-to-be-archived

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/hao-ai-lab/rsipod-to-be-archived) · [官网](https://haoailab.com/blogs/rsipod/) · 组织维护

**给 ML 引擎热更新与多 Agent 共享 GPU 池的基础设施工具**

面向在 AI 基础设施上迭代 ML 引擎的工程师与团队：在引擎保持运行的状态下热替换 Python、Triton/C++/CUDA 内核与 CUDA 图，配合执行校验、日志回滚与崩溃恢复，避免每次改动都冷重启。支持 vLLM、SGLang、Megatron-LM、veRL 等引擎，可通过本地、Docker、gVisor、Slurm 部署，并以 HTTP API 供编码 Agent 调用；附带 SandboxPool 实现多 Agent 共享 GPU 与故障隔离，核心协议有 TLA+ 形式化规约。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 保持权重常驻的热更新：运行时配置/Python/Triton/CUDA 图/.cu 侧库多级分层
- 原子提交、witness 执行校验与约 0.05 s 日志回滚
- SandboxPool 多 Agent GPU 共享，含优先级调度与按 Agent 故障隔离
- 核心协议提供 TLA+ 形式化规约与沙箱验证套件

## 适用场景

- 迭代生产级推理/训练引擎时避免分钟级冷重启
- 让多个编码 Agent 并发修改并验证同一个 GPU 沙箱
- 以 Agent 技能（SKILL.md）形式接入现有编码 Agent 工作流

## 场景标签

 · 领域:ML 基础设施/开发运维

## 证据(README 行号)

> L19: RSIPod provides live hot-reload and multi-agent GPU sharing for RSI workloads on AI infra.
> L25: RSIPod works out of the box with existing serving (vLLM, SGLang), training (Megatron-LM), and RL (veRL, Miles) engi
> L88: - **Teams running autonomous coding agents:** RSIPod give agents a set of standard API to edit-and-verify safely (`

## 星数曲线

```mermaid
xychart-beta
    title "hao-ai-lab/rsipod-to-be-archived 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 14 --> 21
    line [15, 18, 19, 20, 19, 19]
```

2026-12-04 15 → 2026-12-26 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `db4f1af71b0e` · [字段定义](../../DATASET.md)*
