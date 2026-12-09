# lntvan166/claudegate

⭐ 10 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/lntvan166/claudegate) · [官网](https://open-vsx.org/extension/lntvan166/claudegate) · 个人维护

**给 Claude Code 改动做一键接受/回滚的 VS Code 审查扩展**

一个 VS Code/Cursor 扩展：通过向 Claude Code 安装 PreToolUse 钩子，在 Claude 写入文件前快照原始内容，把每处改动以原生 diff 呈现，用户可逐文件或批量接受/拒绝，拒绝即恢复原内容。支持 Pending/Accepted/Rejected 面板、会话归档到 ~/.claudegate/history/、键盘快捷键审查、按会话分组与敏感文件置顶标记。依赖 VS Code 1.85+、Claude Code 与 Python 3.7+；对非 Claude 代理（Cursor Composer、Codex）提供默认关闭的文件系统监视器作为回退捕获途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PreToolUse 钩子在 Claude 写入前快照原文件，每会话仅捕获一次基线
- Pending/Accepted/Rejected 三面板，支持逐文件与批量接受/拒绝及撤销
- 按 Claude 会话分组审查、归档历史会话到本地目录
- 敏感文件（.env、密钥等）匹配后置顶标记而非隐藏

## 适用场景

- 在终端用 Claude Code 改代码时逐个审查其文件改动
- 并行多个 Claude 会话时在一个面板集中审阅各 worktree 的变更
- 误拒后重新应用 Claude 的提案，或撤销已接受的决定

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Stop flying blind when Claude modifies your codebase. Claude Gate captures every file change before it happens and s
> L35: This installs a `PreToolUse` hook into Claude Code that automatically snapshots files before Claude writes them.
> L117: |VS Code 1.85+ or Cursor||

## 星数曲线

```mermaid
xychart-beta
    title "lntvan166/claudegate 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-07 10 → 2026-12-09 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `97a0634d0730` · [字段定义](../../DATASET.md)*
