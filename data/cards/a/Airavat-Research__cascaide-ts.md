# Airavat-Research/cascaide-ts

⭐ 21 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Airavat-Research/cascaide-ts) · [官网](https://www.cascaide-ts.com) · 组织维护

**TS 全栈 agent 运行时：以图方式编排客户端/服务端节点**

以 TypeScript 编写的全栈 agent 运行时与编排框架，可在任意 JS/TS 运行环境中执行。核心机制是将 agent（含 UI）建模为分布式、可观测、带检查点持久化的图，节点可运行于客户端、服务器与 webworker（可使用 OPFS、沙箱执行等浏览器资源）。完整版依赖 Postgres 实现持久化与审计日志，Lite 版为非持久化轻量模式。通过 create-cascaide-app CLI 生成含 3 个示例 agent 的应用，支持 Next.js、React+Hono/Fastify/Express 适配。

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

- 将 agent 与 UI 作为图节点运行，支持客户端/服务器/webworker 三种执行环境
- 完整版基于数据库检查点实现持久化、审计日志与调试时间旅行
- 提供 create-cascaide-app CLI 生成含 ReAct、Supervisor、递归 agent 的全栈应用
- 核心 23kb gzipped，适配 Next.js/React+Express/Hono/Fastify

## 适用场景

- 构建带界面的多 agent 全栈 Web 应用
- 开发无头/CLI 形态的 JS/TS agent 工作流
- 需要检查点持久化与审计追踪的商业 agent 后端
- 快速原型：用 CLI 生成含 HITL 步骤的示例应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Fullstack agent runtime and AI orchestration framework in typescript designed to run anywhere JS/TS can. It was orig
> L7: What it really is is a distributed, observable, durable graph executor. It runs your agents as graphs, including UI.
> L62: |**Description**|The durable, full version requiring a Postgres DB for data persistence.|Non-durable, lightweight v

## 星数曲线

```mermaid
xychart-beta
    title "Airavat-Research/cascaide-ts 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-20", "2026-12-24", "2026-12-26"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-27 19 → 2026-12-26 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `48a1b4b66030` · [字段定义](../../DATASET.md)*
