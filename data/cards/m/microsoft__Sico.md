# microsoft/Sico

⭐ 344 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/microsoft/Sico) · 组织维护

**企业级数字员工平台：构建、运行并与人共进化 AI 数字员工**

微软开源的 Digital Worker 平台，将 AI 劳动单元组织为 Cortex（LLM 推理规划）、Action（技能/工作流/沙箱工具）、Memory（知识/经验）三层结构，面向 BPO 等持续执行场景。包含四个角色（Employer/Operator/Developer/Digital Worker），通过执行、进化、评估三个循环实现人机共进化：执行轨迹经 Reflector→Curator 管线蒸馏为 Playbook 注入后续运行，也可用于模型训练。架构为 Go 后端 + Python 核心 + React 前端，经 gRPC/反向 gRPC 通信，依赖 Docker/Kubernetes 部署及至少一个 LLM 提供商的 API key。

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

- Cortex/Action/Memory 结构化架构与 Playbook 经验注入（training-free 进化）
- LLM Hub 统一接入 OpenAI、Azure OpenAI、Anthropic、Gemini、OpenRouter 及 OpenAI 兼容提供商
- Android 模拟器与 Linux 工作站沙箱池，含步骤级 trace 与可回放运行
- RBAC（JWT+Casbin）、多租户组织管理，支持 Docker Compose 与 Helm/Kubernetes 部署

## 适用场景

- 为 BPO 客户构建并运营 AI 数字员工团队
- 企业以人在环路方式自动化规模化运营流程（黑盒测试/数据处理/客服/内容审核）
- 为特定业务领域开发可从真实任务中持续改进的 AI worker

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L30: Sico — Symbiotic Intelligence for CO-evolution— is an open-source platform for building, managing, and evolving **D
> L123: - **LLM Hub**: unified model runtime with adapters for OpenAI, Azure OpenAI, Anthropic, Gemini, OpenRouter, OpenAI
> L130: - **Deployable everywhere**: Docker Compose for local dev, Kind + Helm for local Kubernetes, Helm charts for produ

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Sico 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 278 --> 350
    line [284, 287, 291, 297, 308, 320, 323, 326, 328, 329, 330, 336, 338, 339, 342, 344, 344]
```

2026-12-02 284 → 2026-12-31 344（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9b26cb1d61b2` · [字段定义](../../DATASET.md)*
