# microsoft/hve-squad

⭐ 35 · PowerShell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/microsoft/hve-squad) · [官网](https://microsoft.github.io/hve-squad/) · 组织维护

**基于 HVE 方法论协调 GitHub Copilot 多 Agent 工作的插件框架**

hve-squad 是基于 HVE 方法论的独立框架，以 GitHub Copilot 插件形式分发，用权威来源的官方元数据与工件协调角色、工作流、门控与项目状态。提供 Squad Coach 咨询型 Agent（读取已安装代码生成带出处的操作指引）、Squad Studio 可视化面板、APM 仓库本地方案、成本上限控制与按角色模型路由（routing=）。要求 PowerShell 7+；相关 MCP 服务器与 MAF 宿主在独立仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Copilot 插件形式安装，含 Squad Coach / Squad Coordinator 等 Agent
- Squad Coach 读取已装代码与文档，生成带出处的 runbook，仅咨询不改动状态
- 支持成本上限（cost-ceiling）与按角色的模型路由（routing=）
- Squad Studio 提供卡片式可视化流程，面向非技术用户

## 适用场景

- 在 VS Code / Copilot CLI / Copilot 应用中用多个 Agent 协作完成开发任务
- 让 Coach Agent 根据项目现状推荐最简配置并给出操作步骤
- 为多团队应用现代化项目设置联合（federation）拓扑

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8:  HVE Squad is an independent framework based on the HVE methodology. It coordinates roles,
> L10:  sources. The self-contained GitHub Copilot plugin includes the HVE Squad framework and the
> L143: Use the plugin for VS Code, Copilot CLI, and the Copilot app. Use APM only when the customization

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/hve-squad 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-25"]
    y-axis "stars" 22 --> 36
    line [23, 24, 25, 26, 27, 30, 31, 33, 34, 35, 35]
```

2026-11-26 23 → 2026-12-25 35（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `68db9abf125a` · [字段定义](../../DATASET.md)*
