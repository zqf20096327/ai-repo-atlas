# oryx-labs/oryxos

⭐ 226 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/oryx-labs/oryxos) · [官网](https://oryx-labs.github.io/oryxos/) · 组织维护 · 中文 README

**面向企业的自托管分布式 AI Agent 运行与治理平台**

OryxOS 定位为企业 AI 应用的共享运行基础（Agent Harness OS）：将 Agent、模型、知识库、Tools、MCP 服务器与 Flows 组合到统一运行时上，并强制每个 Task 走统一的身份、授权、策略、审批、模型路由、工具执行、审计、追踪与成本归集路径。核心能力包括 Agent/Task 生命周期运行时、按质量/延迟/成本/数据边界的模型路由、知识与上下文管理、MCP 与企业集成、治理运行时与可观测运维。默认以内置 mock Provider 启动，无需 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent/Task 统一生命周期运行时（上下文、环境、会话、记忆、工件、证据）
- 按质量、延迟、成本与数据边界做模型路由与成本优化
- 治理内嵌于执行路径：身份、授权、策略、审批、沙箱边界与审计
- MCP native，支持内置 Tools、MCP 服务器、Skills 与自定义扩展

## 适用场景

- 在企业内部受控环境中构建和运行研发自动化、知识支持、工单协作等 AI 应用
- 为团队提供共享的 Agent 运行时与治理策略统一管理
- 对 AI 执行做审计、追踪与成本归集

## 场景标签

`模型网关` `LLM 可观测性` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4:  An open-source, self-hosted Agent Harness OS for the enterprise.
> L20: Its core principle is simple: applications can freely compose capabilities, but they cannot bypass governance. Ever

## 星数曲线

```mermaid
xychart-beta
    title "oryx-labs/oryxos 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 217 --> 228
    line [218, 219, 221, 222, 223, 225, 226, 227, 227]
```

2026-12-04 218 → 2027-01-02 227（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `57040dadf12e` · [字段定义](../../DATASET.md)*
