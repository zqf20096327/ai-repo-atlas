# microsoft/agent-framework-durable-extension

⭐ 28 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/microsoft/agent-framework-durable-extension) · 组织维护

**为 Microsoft Agent Framework 提供 .NET/Python 持久任务扩展**

Microsoft Agent Framework 的 Durable Task 扩展源码仓库，覆盖 .NET 与 Python：提供自托管/控制台/容器/AKS 场景下的持久代理（durable agents）与持久工作流包，以及 Azure Functions 托管包。README 给出 NuGet/PyPI 安装命令、仓库结构、构建测试流程与本地集成测试所需基础设施（Durable Task Scheduler 模拟器、Azurite、Redis、Azure Functions Core Tools）。完整框架源码位于 microsoft/agent-framework 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 .NET 与 Python 双语言的持久代理与持久工作流包
- 支持自托管、控制台、容器、AKS 及 Azure Functions 多种托管模式
- 提供单元/集成测试、示例与 CI 工作流

## 适用场景

- 在 .NET 或 Python 应用中运行持久化的 AI 代理与工作流
- 在 Azure Functions 中托管持久代理
- 为 Agent Framework 扩展开发搭建本地集成测试环境

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: This repository contains the Durable Task extensions for Microsoft Agent Framework across .NET and Python.
> L7: - .NET durable agents and durable workflows for console apps.
> L9: - Python Durable Task integration for Microsoft Agent Framework.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/agent-framework-durable-extension 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-21"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 26, 27, 28, 28]
```

2026-11-22 25 → 2026-12-21 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `29fdd8e8c954` · [字段定义](../../DATASET.md)*
