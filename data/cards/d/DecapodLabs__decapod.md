# DecapodLabs/decapod

⭐ 249 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/DecapodLabs/decapod) · [官网](https://decapodlabs.ai) · 组织维护

**让编码 Agent 遵循仓库规范并提交前出具验证证明的治理内核**

Decapod 是一个以仓库为本、与具体 Agent 无关的治理内核（Rust CLI，本地优先、无常驻进程）。它把项目意图、决策、任务所有权、验证规则与未完成状态存进仓库内的 .decapod/ 目录：Agent 编辑前先读取项目意图，在隔离的 Git worktree 中工作，对候选 commit 运行真实校验并留下可检查的证明。支持多 Agent 并行认领任务与跨会话交接。本地模式免费、离线、无需账号；另提供可选的远程 Buildkite 预检与 darkmatter 共享后端。Homebrew 提供 macOS/Linux 预编译二进制，无需 Rust 工具链。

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

- 意图/决策/所有权/规则/完成/连续性六类治理状态持久化在仓库内
- Agent 在隔离 Git worktree 工作，校验结果绑定到具体 commit
- 跨会话与跨 Agent 交接未完成的义务与验证状态
- 内置可贡献的工程 Constitution 参考层与项目级 OVERRIDE.md

## 适用场景

- 多个编码 Agent 并行开发时避免任务冲突
- 会话重置或更换 Agent 后继续未完成的工作
- PR 打开前留存项目真实校验通过的证据

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L34:  Decapod governance kernel: persistent state, enforced boundaries, and commit-bound proof.
> L38: Under the hood, Decapod is a daemonless, local-first **metacognitive governance kernel**. An agent plans and implem
> L94: Decapod is a **Rust CLI**. Each invocation runs, returns its result, and exits. It is local-first and daemonless.

## 星数曲线

```mermaid
xychart-beta
    title "DecapodLabs/decapod 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 239 --> 250
    line [240, 242, 243, 242, 243, 242, 243, 249, 249]
```

2026-11-27 240 → 2026-12-26 249（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e1a75651a930` · [字段定义](../../DATASET.md)*
