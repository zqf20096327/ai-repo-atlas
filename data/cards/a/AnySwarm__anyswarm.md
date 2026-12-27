# AnySwarm/anyswarm

⭐ 23 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/AnySwarm/anyswarm) · [官网](https://anyswarm.github.io/anyswarm/) · 组织维护 · 中文 README

**给开发者构建多智能体协同的 TypeScript SDK 与 CLI**

AnySwarm 提供 TypeScript SDK 与 CLI，将 Agent 协作方式（Harness）与隔离、监督、观测（Runtime）分层：开发者编写宿主治理的 Services、Agent Profiles 与权限、编排与事件、独立验收检查，Runtime 负责隔离的 OpenSandbox 执行、宿主侧模型凭证管理与产物收集。CLI 支持本地 Codex 或 Pi 对等端运行任务、发送消息、spawn 分支、检查记录与关闭，并内置浏览器版 Trace Viewer 查看执行时间线。要求 Node.js 22.19+；隔离路径需 Docker 与 Pi/Codex。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Harness/Runtime 分层：协作逻辑与隔离执行解耦
- CLI 支持本地对等端、消息传递、spawn 分支与 run 记录检查
- 内置零依赖浏览器 Trace Viewer 查看时间线与模型交换
- 提供 Subagents/TaskPool/Substrate 三种协作模式设计配方

## 适用场景

- 让多个 coding agent 在隔离沙箱中协作修改仓库
- 构建自定义的多 Agent 编排 Harness
- 事后审计每个 Agent 的执行记录与产物导出

## 场景标签

`多智能体` `Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L47: AnySwarm separates **how Agents collaborate (the Harness)** from **how Agents are isolated, supervised, and observe
> L7:  Run local Codex or Pi peers on a task, inspect existing run records, or build a custom Harness with the TypeScript 

## 星数曲线

```mermaid
xychart-beta
    title "AnySwarm/anyswarm 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-27"]
    y-axis "stars" 16 --> 24
    line [17, 23, 23]
```

2026-12-09 17 → 2026-12-27 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8ad9d2807cd2` · [字段定义](../../DATASET.md)*
