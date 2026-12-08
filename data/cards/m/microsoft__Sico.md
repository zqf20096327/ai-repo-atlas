# microsoft/Sico

⭐ 308 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/microsoft/Sico) · 组织维护

**企业 Digital Worker 平台：构建、管理与持续演进 AI 劳动单元**

微软开源的平台，用于构建、管理和演进 Digital Worker——与人类操作员在生产任务中共同演进的 AI 执行单元。采用 Cortex（推理）/ Action（执行）/ Memory（记忆）架构，通过执行、演进、评估三个循环组织工作：执行循环产生带追踪的沙箱运行轨迹，演进循环以 Reflector→Curator 管道蒸馏为 Playbook 注入后续运行。支持多租户、RBAC、经验学习与沙箱（Android 模拟器/Linux 工作站）。技术栈为 Go 后端 + Python 核心 + React 前端，提供 Docker Compose 与 Kubernetes 部署方式。面向 BPO 服务商、企业与领域开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cortex/Action/Memory 三层架构的 Digital Worker 能力单元
- Reflector→Curator 经验学习管道，Playbook 免训练注入下次运行
- LLM Hub 统一接入 OpenAI/Azure/Anthropic/Gemini/OpenRouter 等
- 沙箱系统（Android 模拟器与 Linux 工作站）带实时视图与操作轨迹

## 适用场景

- 为 BPO 客户构建并运营 AI 工作团队
- 将客户支持、内容审核等流程交给 Digital Worker 持续执行
- 在操作员监督下让 agent 从真实任务中积累经验

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L29: Sico — Symbiotic Intelligence for CO-evolution— is an open-source platform for building, managing, and evolving **D
> L122: - **LLM Hub**: unified model runtime with adapters for OpenAI, Azure OpenAI, Anthropic, Gemini, OpenRouter, OpenAI
> L129: - **Deployable everywhere**: Docker Compose for local dev, Kind + Helm for local Kubernetes, Helm charts for produ

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Sico 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 283 --> 298
    line [284, 287, 291, 297, 297]
```

2026-11-08 284 → 2026-12-08 297（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e15cf59e5a88` · [字段定义](../../DATASET.md)*
