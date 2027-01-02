# DrejT/alineo

⭐ 51 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/DrejT/alineo) · [官网](https://alineo.tech) · 个人维护

**沙箱化 AI agent 集群的控制平面：运行、分叉、暂停与检查点**

以 TypeScript SDK、守护进程（alineod）与 CLI 形式提供的控制平面，用于管理在各自 OpenSandbox 容器中运行的 agent 集群。核心机制包括：从运行中的沙箱分叉子 agent（保留 checkout 与已装依赖）、运行中转向/暂停/恢复、守护进程崩溃后通过账本重放重接进行中的回合、风险工具调用与网络出口的人工审批门控、所有执行与工具调用记录到 SQLite 或 Postgres 账本。前置依赖 Docker 与 Bun；init 引导选择 harness（Pi、Claude Code 或 Codex）与模型 provider，并提供 MCP server 供外部编码 agent 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从运行中的沙箱分叉子 agent，继承 checkout 与已装包
- 转向/暂停/恢复：无需重启即可干预进行中的回合
- 守护进程账本重放与重接，崩溃不丢失集群
- 风险工具调用与网络出口的人工审批门控，SQLite/Postgres 审计账本

## 适用场景

- 用多个分叉的 reviewer agent 对一个代码仓库做集群式评审再合并结论
- 在编码 agent 里通过 MCP server 启动并管理其他 agent 运行
- 需要对 agent 执行与工具调用留存完整审计记录的团队
- 本地无账号运行多个沙箱隔离的 agent 工作流

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A control plane for swarms of sandboxed agents.**
> L106: Agent products give you one agent. Sandbox providers give you a box. alineo is the layer between them: it runs man

## 星数曲线

```mermaid
xychart-beta
    title "DrejT/alineo 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 44 --> 50
    line [45, 46, 47, 49, 49]
```

2026-12-04 45 → 2027-01-02 49（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5b6f807c1e20` · [字段定义](../../DATASET.md)*
