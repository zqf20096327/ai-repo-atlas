# AnySwarm/anyswarm

⭐ 23 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/AnySwarm/anyswarm) · [官网](https://anyswarm.github.io/anyswarm/) · 组织维护 · 中文 README

**多智能体 Harness 的 TypeScript SDK 与 CLI：隔离运行可观测**

提供 SDK 与 CLI 两种形态，用于构建多个隔离 Agent 协作的 Harness。核心机制是分离协作层与运行时层：宿主治理的 Service（JSON Schema 校验、按 Profile 的 ACL、caller 身份）、Agent Profile 与权限、TypeScript 编排与事件、独立验收检查；运行时负责 OpenSandbox 隔离执行、模型密钥仅留宿主、分区归档与 Stop→Export→Delete 清理，并内置浏览器 Trace Viewer。需要 Node.js ≥22.19、Git 与运行中的 Docker 引擎。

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

- 宿主治理的 typed Service：JSON Schema 校验 + per-profile ACL + 不可伪造 caller 身份
- 模型 API 密钥仅存宿主 Controller，不注入容器
- 内置零依赖浏览器 Trace Viewer（anyswarm trace），支持 SSH 端口转发
- 同一运行时可切换 Subagents/TaskPool/Substrate/AutoResearch 编排契约

## 适用场景

- 用 TypeScript 定义多 Agent 分工流程并产出可检查的运行结果
- 让 Coding Agent（Claude Code/Codex/Cursor）按 Runbook 自行完成环境安装
- 本地浏览器中回放与诊断 Agent 运行时间线与 Service 交接

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Build teams of isolated Agents that share findings, use host Services, and leave inspectable results. Define the wo
> L21: AnySwarm separates **how Agents collaborate (the Harness)** from **how Agents are isolated, supervised, and observe

## 星数曲线

```mermaid
xychart-beta
    title "AnySwarm/anyswarm 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 16 --> 24
    line [17, 23, 23]
```

2026-12-09 17 → 2026-12-11 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3d347c9adb3a` · [字段定义](../../DATASET.md)*
