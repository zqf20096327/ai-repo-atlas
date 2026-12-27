# microsoft/hve-squad

⭐ 35 · PowerShell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/microsoft/hve-squad) · [官网](https://microsoft.github.io/hve-squad/) · 组织维护

**基于 HVE 方法协调 GitHub Copilot 多智能体工作的插件框架**

hve-squad 是一个独立框架插件，按 HVE 方法论协调角色、工作流、门控与项目状态，分发为 GitHub Copilot 插件（含钉版的 HVE Core 组件），支持 VS Code Copilot Chat、Copilot CLI 与 Copilot App 三个宿主。提供 Squad Coach 咨询型 agent 给出带出处的操作手册、面向非技术用户的 HVE Squad Studio 画布界面、团队经验沉淀、成本上限与远程审批机制；另以 APM 包作为仓库本地回退安装方式，并有独立的 MCP server 与 MAF host 仓库。安装前置条件为 PowerShell 7+。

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

- 以 Copilot 插件形式分发，覆盖 VS Code、Copilot CLI、Copilot App 三个宿主
- Squad Coach 咨询型 agent 读取已安装代码与文档，生成带出处引用的 runbook
- HVE Squad Studio 画布界面，面向非技术用户以卡片/按钮替代聊天语法
- 成本上限（cost-ceiling）、远程审批与团队经验（Team learnings）沉淀机制

## 适用场景

- 用 GitHub Copilot 协调多角色 squad 完成应用现代化等工程任务
- 非技术或初次使用 AI 的用户通过画布界面引导完成项目搭建
- 为 squad 运行设置精确的成本消耗上限与审批流程
- 在团队间沉淀并复用运行经验（私有/项目/SharePoint/Teams 存储）

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8:  HVE Squad is an independent framework based on the HVE methodology. It coordinates roles,
> L10:  sources. The self-contained GitHub Copilot plugin includes the HVE Squad framework and the
> L147: Use the plugin for VS Code, Copilot CLI, and the Copilot app. Use APM only when the customization

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/hve-squad 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-27"]
    y-axis "stars" 24 --> 36
    line [25, 26, 27, 30, 31, 33, 34, 35, 35]
```

2026-11-28 25 → 2026-12-27 35（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cce7981c090a` · [字段定义](../../DATASET.md)*
