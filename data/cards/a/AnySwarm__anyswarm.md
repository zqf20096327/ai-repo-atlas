# AnySwarm/anyswarm

⭐ 23 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/AnySwarm/anyswarm) · [官网](https://anyswarm.github.io/anyswarm/) · 组织维护 · 中文 README

**多智能体协作 TypeScript SDK 与 CLI：隔离运行并可审查**

AnySwarm 提供 CLI 与 TypeScript SDK，将「智能体协作方式（Harness）」与「隔离/监督/观测（Runtime）」分离：本地可运行 Codex 或 Pi peers 执行任务，SDK 侧提供带认证的 Service 调用、Agent Profiles 权限、编排事件与独立验收检查，执行在 OpenSandbox 中隔离进行，模型凭证保留在宿主。内置 Trace Viewer 可在浏览器中查看运行时间线、Service 交接与导出工件。需 Node.js 22.19+；隔离路径需 Docker 与已安装的 Pi 或 Codex。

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

- CLI 启动多智能体任务并提供 list/send/spawn/inspect/close 控制
- 内置 Trace Viewer 浏览器查看每次运行的执行记录
- 三种协作模式文档：Subagents、TaskPool、Substrate
- 宿主网关管理模型访问，凭证不进入沙箱

## 适用场景

- 在本地对同一任务运行多个 coding agent 并审查各自改动
- 用 TypeScript 编写自定义的多智能体协作 Harness
- 在浏览器中回放与检查多智能体运行记录

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L43: AnySwarm separates **how Agents collaborate (the Harness)** from **how Agents are isolated, supervised, and observe
> L48: - **Isolated SDK execution** — Run `anyswarm setup` to prepare local OpenSandbox, or configure a trusted Sandbox Pr

## 星数曲线

```mermaid
xychart-beta
    title "AnySwarm/anyswarm 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-25"]
    y-axis "stars" 16 --> 24
    line [17, 23, 23]
```

2026-12-09 17 → 2026-12-25 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4350dda83a74` · [字段定义](../../DATASET.md)*
