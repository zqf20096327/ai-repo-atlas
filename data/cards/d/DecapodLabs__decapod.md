# DecapodLabs/decapod

⭐ 249 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/DecapodLabs/decapod) · [官网](https://decapodlabs.ai) · 组织维护

**为 AI 编码 agent 提供仓库内治理内核：意图共享与提交级证明**

Decapod 是一个 Rust 编写的本地优先、无守护进程的治理内核 CLI，把项目意图、约束、任务所有权与验证状态存进仓库的 .decapod/ 目录。它不替代编码 agent，而是在 agent 工作循环中提供项目指引：编辑前读取意图、在隔离 Git worktree 工作、对候选提交运行真实验证检查、产出可审查的证明工件，未解决事项可跨会话与跨 agent 交接。支持本地或远端 Buildkite 预检，内置可社区贡献的工程 Constitution 参考层，项目可用 OVERRIDE.md 覆盖。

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

- 提交绑定的验证检查与可审查证明工件
- 隔离 Git worktree 与任务所有权/重叠检查
- 跨会话与跨 agent 的未完成义务交接
- 嵌入全局 Constitution + 项目级 OVERRIDE.md 覆盖

## 适用场景

- 多个编码 agent 并行开发时保持任务边界与所有权清晰
- PR 打开前证明每个提交通过了项目要求的检查
- 会话重置或换 agent 后恢复计划、决策与验证状态

## 场景标签

`编码 Agent` `Agent 框架` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L18:  Decapod governance kernel: persistent state, enforced boundaries, and commit-bound proof.
> L92: Decapod is a **Rust CLI**. Each invocation runs, returns its result, and exits. It is local-first and daemonless.

## 星数曲线

```mermaid
xychart-beta
    title "DecapodLabs/decapod 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 239 --> 250
    line [240, 242, 243, 242, 243, 242, 243, 249, 249]
```

2026-11-26 240 → 2026-12-25 249（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0a358e6b5de5` · [字段定义](../../DATASET.md)*
