# DrejT/alineo

⭐ 51 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/DrejT/alineo) · [官网](https://alineo.tech) · 个人维护

**沙箱化 agent 集群的控制平面：运行/分叉/暂停/转向/检查点**

以 TypeScript SDK、alineod 守护进程与 CLI 提供的 agent 集群控制平面：每个 agent 运行在独立 OpenSandbox Docker 容器内，支持从运行中沙箱分叉子 agent、中途转向或暂停、崩溃后重放账本恢复。工具调用与网络出口可设人工审批门禁，执行记录写入 SQLite/Postgres 账本。本地运行无需账号，Apache 2.0 许可，需 Docker 与 Bun，通过 init 选择 harness（Pi/Claude Code/Codex）与模型 provider。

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

- 从运行中的沙箱分叉子 agent，保留 checkout 与已装依赖
- 中途转向/暂停/恢复，无需重启 agent
- 守护进程崩溃后重放账本并重连进行中的 turn
- 风险工具调用与网络出口人工审批门禁，执行记录入 SQLite/Postgres 账本

## 适用场景

- 让多个 agent 在各自隔离沙箱中并行做代码评审并合并结论
- 需要对 agent 的执行与工具调用留审计记录的团队
- 在 agent 执行高风险操作前设人工审批关卡

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A control plane for swarms of sandboxed agents.**
> L106: Agent products give you one agent. Sandbox providers give you a box. alineo is the layer between them: it runs man
> L68: Agents run Pi inside OpenSandbox containers.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d221f69b8645` · [字段定义](../../DATASET.md)*
