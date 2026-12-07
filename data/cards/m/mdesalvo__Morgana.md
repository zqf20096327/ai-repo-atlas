# mdesalvo/Morgana

⭐ 11 · C# · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/mdesalvo/Morgana) · [官网](https://mdesalvo.github.io/Morgana/) · 个人维护

**基于 .NET 与 Akka.NET 的多智能体对话 AI 框架**

Morgana 是一个对话式 AI 框架，采用多智能体（multi-agent）架构，基于 .NET 10 构建，通过 Akka.NET 的 actor 模型编排多个专职 AI Agent 协作完成理解、分类与处理客户咨询。框架集成 Microsoft.Agents.AI、Model Context Protocol 与 Agent to Agent Protocol，并通过 OpenTelemetry 提供可观测性；仓库附带的 Cauldron、Grimoire、Rune、Alembic 等组件以 Docker 镜像形式分发，支持多渠道部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Akka.NET actor 模型的多智能体编排架构
- 支持 Model Context Protocol（MCP）与 Agent to Agent Protocol（A2A）
- 组件以 Docker 镜像分发（Cauldron/Grimoire/Rune/Alembic）
- 集成 OpenTelemetry 可观测性

## 适用场景

- 构建多 Agent 协作的客户咨询处理系统
- 在 .NET 技术栈中接入 MCP 与 A2A 协议的智能体编排
- 通过 Docker 部署多渠道对话 AI 服务

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  .NET 10
> L4:  Akka.NET
> L15:  Welcome dear wonderer. I am Morgana, a magical witch assistant equipped with an enchanted grimoire powered by AI, 

## 星数曲线

```mermaid
xychart-beta
    title "mdesalvo/Morgana 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-05 11 → 2026-12-07 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `e62ce8ef287c` · [字段定义](../../DATASET.md)*
