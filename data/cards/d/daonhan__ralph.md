# daonhan/ralph

⭐ 23 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/daonhan/ralph) · [官网](https://www.npmjs.com/package/@daonhan/ralph) · 个人维护

**在 Docker 沙箱中循环运行 Claude Code/Codex 完成开发任务的编排 CLI**

Ralph 是一个自治编码代理循环工具：在自定义 Docker 镜像沙箱内驱动 Claude Code（默认）或 Codex，按 implementer→reviewer 阶段链迭代，直到计划/PRD 完成或 GitHub issue 处理完毕。提供两个入口：ralph-afk（计划/PRD 驱动，以 sentinel 标记结束）和 ralph-ghafk（经 gh 拉取 GitHub issue 驱动）。支持 detach、重试、通知，模型与 effort 按固定优先级解析。注意默认 bind-mount 宿主 Docker socket，等于授予 root 级访问，须以 RALPH_DOCKER_SOCK=0 关闭。以 Node monorepo 提供 CLI 与库两个包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- implementer→reviewer 迭代循环，implementer 以 <promise>NO MORE TASKS</promise> 作为退出门控
- ralph-afk（计划驱动）与 ralph-ghafk（GitHub issue 驱动）两种 AFK 入口
- 沙箱内运行 agent，凭据从宿主 bind-mount，支持 Windows/WSL/macOS/Linux
- 模型与 reasoning effort 按四级优先级（flag→per-agent 环境变量→全局变量→默认）解析

## 适用场景

- 扔给它一份计划/PRD 文档，无人值守循环实现直到完成
- 让 agent 逐个处理仓库的开放 GitHub issue
- 在 Docker 沙箱中隔离运行编码代理并保留每次运行的 ndjson 日志

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: Ralph drives Claude Code by default, or Codex when selected with
> L9: `--agent codex`, against a target repository in an iterating implementer →
> L16: - **`@daonhan/ralph-core`** — library: iteration loop, docker runner, template renderer, stage registry. Importable
> L17: - **`@daonhan/ralph`** — CLI: exposes `ralph-afk` and `ralph-ghafk` bin entries. Depends on `@daonhan/ralph-core`.

## 星数曲线

```mermaid
xychart-beta
    title "daonhan/ralph 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-22 23 → 2026-12-21 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c872bb943843` · [字段定义](../../DATASET.md)*
