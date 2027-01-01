# shoaldev/coris

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/shoaldev/coris) · 个人维护

**并行运行与审查 AI 编码 agent 的桌面开发环境**

以 Rust 与 GPUI 编写的桌面应用（ADE），用于运行和监督 AI 编码 agent：并行开多个会话（可用 git worktree 隔离）、按 hunk/文件/轮次保留或拒绝 agent 改动、支持 checkpoint 回退与会话分叉。内置文件浏览、代码编辑器、Git 图形化操作、任务运行与终端；通过 Agent Client Protocol 接入任意 agent，凭据存系统钥匙串。目前 alpha 阶段，仅支持 Claude Code 与 Codex，运行于 macOS 和 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 并行运行多个 agent 会话，同一任务可发给多个 agent 比较结果
- 按 hunk、文件或轮次审查并保留/拒绝 agent 的改动
- 通过 Agent Client Protocol 接入任意兼容 agent，应用不存 API key
- 内置 git worktree、commit graph、交互式 rebase 与 checkpoint 回退

## 适用场景

- 同时派发多个编码 agent 并行处理任务
- 逐块审查 agent 的代码改动后再合并
- 给多个 agent 同一任务挑选更好的结果
- 在可视化 commit graph 中处理 agent 留下的提交

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Coris is an agent development environment (ADE): a Rust-native desktop app for
> L9: running and supervising AI coding agents (Claude Code, Codex and others), with
> L46: - **Your own agents and logins.** Add any agent that speaks the

## 星数曲线

```mermaid
xychart-beta
    title "shoaldev/coris 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-24 5 → 2027-01-01 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6c37be829fee` · [字段定义](../../DATASET.md)*
