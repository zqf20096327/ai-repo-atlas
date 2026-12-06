# escapeboy/agent-fleet-o

⭐ 84 · PHP · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/escapeboy/agent-fleet-o) · [官网](https://fleetq.net) · 个人维护

**自托管的 AI Agent 编排平台：构建、运行、监控多 Agent 系统**

FleetQ 是一个基于 Laravel/Livewire 的开源自托管 Agent 编排平台，提供可视化 DAG 工作流（8 种节点类型）、多 Agent crew（协调/质检/worker 角色）、人工审批、预算信用账本与完整审计追踪。平台暴露 670+ 个 MCP 工具供外部 LLM 程序化调用，支持 BYOK 接入 Anthropic/OpenAI/Google 及本地运行时（Ollama/LM Studio/vLLM/llama.cpp），含 OpenTelemetry 可观测性与租户隔离。AGPLv3 许可，可 Docker Compose 部署，另提供托管云版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化 DAG 工作流（8 种节点类型）与 20 阶段实验管线
- 670+ MCP 工具覆盖 60+ 领域，外部 LLM 可程序化驱动平台
- 分级风险治理：工具调用走 auto/ask/reject 策略并附审计追踪
- BYOK + 本地 LLM 支持（Ollama/LM Studio/vLLM/llama.cpp），无厂商锁定

## 适用场景

- 自托管搭建多 Agent 协作系统的任务控制台
- 对 Agent 的 git push、集成写入等真实操作做审批与审计
- 用定时项目长期运行有预算上限的 Agent 任务
- 把平台能力通过 MCP 暴露给 Claude Desktop/Cursor 等外部工具

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **Self-hosted mission control for AI agents.** Build, run, and monitor autonomous multi-agent systems with a visua
> L22: - 🧩 **670+ MCP tools across 60+ domains** — every feature is exposed via Model Context Protocol, so any LLM (Claude

## 星数曲线

```mermaid
xychart-beta
    title "escapeboy/agent-fleet-o 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-25", "2026-12-06"]
    y-axis "stars" 75 --> 85
    line [76, 78, 79, 80, 81, 83, 84, 84]
```

2026-11-06 76 → 2026-12-06 84（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0ec8b88a65cf` · [字段定义](../../DATASET.md)*
