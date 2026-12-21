# ryckakas/swarmed

⭐ 4 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ryckakas/swarmed) · [官网](https://swarmed.kauneckas.dev) · 个人维护

**并行运行多个编码 agent 的 Rust 桌面应用与 CLI**

Swarmed 接收一个 git 仓库与任务描述，为每个任务创建独立分支、git worktree 和端口，并在其中启动编码 agent；支持 Claude Code、Codex、OpenCode、Cursor 及任何说 Agent Client Protocol 的 agent。可同时运行多个任务互不干扰，会话可在重启后存活，任务可从 GitHub issue 发起并完成到合并 PR；每个任务带独立 Chrome 实例。桌面应用与 `swarmed` CLI 共用一个 Rust 核心。目前官方发布仅构建了 macOS 版本。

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

- 每个任务独立的分支、git worktree 与端口，多任务并行
- 会话跨重启存活，可 fork 到其他 agent
- 会话内以图表、表格、mock-up 形式展示 agent 回答
- 从 GitHub issue 到合并 PR 的完整任务流程

## 适用场景

- 同时让多个 agent 在不同分支上处理不同任务
- 从 GitHub issue 一路走完提交、推送、PR 与合并
- 在手机上接续 Claude Code 云端会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Run coding agents side by side, each on a branch and in a worktree of its own.**
> L11: desktop app and a `swarmed` command, over one Rust core.
> L66: `cargo install swarmed` builds the command alone. The releases are built for macOS so far, so

## 星数曲线

```mermaid
xychart-beta
    title "ryckakas/swarmed 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-21"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-21 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `178dd6efdfd5` · [字段定义](../../DATASET.md)*
