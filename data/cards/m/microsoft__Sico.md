# microsoft/Sico

⭐ 344 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/microsoft/Sico) · 组织维护

**企业数字员工平台：构建、管理并与人协同演进 AI 劳动单元**

微软开源的 Digital Worker 平台，将 AI 劳动单元定义为 Cortex（LLM 推理）/Action（技能、工作流、沙箱工具）/Memory（经验与知识）三层结构，通过执行、演进、评估三环与人类 Operator 形成 Co-Evolution 循环：任务轨迹经 Reflector→Curator 蒸馏为 Playbook 注入下次运行，亦可回灌模型训练。面向 BPO、企业流程自动化与领域 AI worker 开发者，角色分为 Employer/Operator/Developer/Digital Worker。部署依赖 Docker，支持 Compose 与 Kind+Helm。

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

- Cortex/Action/Memory 结构化架构与三层执行-演进-评估循环
- Experience Learning：任务轨迹蒸馏为 Playbook 无需重训即可注入运行
- LLM Hub 适配 OpenAI/Azure/Anthropic/Gemini/OpenRouter 等多种后端
- Android 模拟器与 Linux 工作站沙箱，带步骤级轨迹与可回放运行

## 适用场景

- 为 BPO 客户搭建可长期运行的 AI 工作队伍
- 企业用 Digital Worker 承接黑盒测试、数据处理、客服等流程
- 开发者基于沙箱与技能体系构建领域 AI worker

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L29: Sico — Symbiotic Intelligence for CO-evolution— is an open-source platform for building, managing, and evolving **D
> L110: - **Core**: agent reasoning, tool execution, LLM orchestration, experience accumulation.
> L121: - **Multi-service platform**: Go backend, Python core, React frontend, communicating over gRPC and a bidirectional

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ae8f4fef7312` · [字段定义](../../DATASET.md)*
