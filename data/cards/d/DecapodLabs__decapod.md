# DecapodLabs/decapod

⭐ 253 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/DecapodLabs/decapod) · [官网](https://decapodlabs.ai/decapod.html) · 组织维护

**为 AI 编码代理提供仓库内治理与提交级验证的工具**

Decapod 是一个以 Rust CLI 实现的仓库原生治理内核：将项目意图、规格、决策、任务所有权与验证状态保存在仓库的 .decapod/ 目录中，让编码代理在隔离 Git worktree 中工作，并对候选提交运行真实校验，校验未通过则完成状态保持未决。它面向使用 Claude Code、Cursor 等多种编码代理的开发者，跨会话与代理交接保留未完成义务，本地模式免费、离线、无需账号。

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

- 代理编辑前读取项目意图，变更须由提交级校验证据支撑
- 隔离 Git worktree 与任务所有权检查，支持多代理并行
- 规划、决策与未解决验证状态跨会话/跨代理交接延续
- Homebrew 提供免 Rust 工具链的预编译二进制（macOS/Linux）

## 适用场景

- 多个编码代理在同一仓库并行开发时避免任务冲突
- 代理会话重置或换手后继续未完成的任务与验证
- 在 PR 打开前留存符合项目校验要求的可检查证据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34:  Decapod governance kernel: persistent state, enforced boundaries, and commit-bound proof.
> L38: Under the hood, Decapod is a daemonless, local-first **metacognitive governance kernel**. An agent plans and implem
> L94: Decapod is a **Rust CLI**. Each invocation runs, returns its result, and exits. It is local-first and daemonless.

## 星数曲线

```mermaid
xychart-beta
    title "DecapodLabs/decapod 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 241 --> 254
    line [242, 243, 242, 243, 242, 243, 249, 251, 252, 253, 253]
```

2026-12-02 242 → 2026-12-31 253（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2dcb4cd31437` · [字段定义](../../DATASET.md)*
