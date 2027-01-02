# DecapodLabs/decapod

⭐ 255 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/DecapodLabs/decapod) · [官网](https://decapodlabs.ai/decapod.html) · 组织维护

**为 AI 编码 agent 提供仓库内治理内核与验证凭证**

Decapod 是一个由编码 agent 驱动的本地优先治理内核与控制面，以 Rust CLI 与结构化 RPC 形式提供，用户不直接操作其 CLI，而是通过 Cursor、Claude Code 等编码 agent 发起。它在仓库内持久化项目意图、决策、任务所有权与验证状态，用隔离 Git worktree 执行并行任务，把校验结果绑定到具体提交，并在 PR 前留下可检查的凭证。状态以普通文件存于 .decapod/ 目录，会话重置或换 agent 后可继续。默认本地模式离线运行，无账号与后台遥测。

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

- Rust CLI 与 RPC 内核，由编码 agent 自主调用，daemonless 本地优先
- 任务租约与 Git worktree 隔离，支持多 agent 并行且不冲突
- 校验结果绑定具体提交，生成可检查的完成凭证（receipts）
- 会话间交接：意图、约束、决策与未完成校验随仓库延续

## 适用场景

- 多 agent 并行开发同一仓库时避免任务重叠与文件冲突
- 会话重置或更换 agent 后恢复任务上下文与未完成校验
- PR 打开前核验候选提交上的实际校验证据
- 切换 AI 供应商后仍能从 Git 仓库读取目标、规则与证据

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Humans do not interface with Decapod. Decapod is an agent interface — an industrial-grade governance kernel and con
> L40: Under the hood, Decapod is a daemonless, local-first **metacognitive governance kernel**. You express desired outco
> L128: Decapod is a **Rust CLI and structured RPC kernel** driven by coding agents. Each agent invocation runs, returns i

## 星数曲线

```mermaid
xychart-beta
    title "DecapodLabs/decapod 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 241 --> 256
    line [243, 242, 243, 242, 243, 249, 251, 252, 253, 255, 255]
```

2026-12-04 243 → 2027-01-02 255（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a09a29f89a3f` · [字段定义](../../DATASET.md)*
