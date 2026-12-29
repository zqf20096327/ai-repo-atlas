# rossbuckley/tookliberties

⭐ 13 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/rossbuckley/tookliberties) · [官网](https://tookliberties.com) · 个人维护

**审查 AI agent 提交的代码改动，捕捉未经请求的测试改写与 CI 关闭**

单文件、零依赖的静态扫描工具，读取 git diff 并结合请求上下文（PR 标题/描述或本地 Claude Code、Codex、Antigravity 会话），按 50 多种决策模式检查被改写的测试期望、被删除的检查项、被关闭的 CI 任务等未请求改动，按可撤销难度分级输出，干净 PR 保持沉默。默认路径不调用模型、不联网；--deep 为可选的模型辅助分析。提供 GitHub Actions、本地 CLI 与 git hooks 集成，发布 beta 评测数据并声明误报率限制。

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

- 单文件零依赖、无 API key，默认分析不联网且不运行用户代码
- 按 Can't undo / Hard to undo / Costly / Easy 四级分级报告 50+ 种决策类型
- 测试期望改写检查覆盖 Python、JavaScript、TypeScript、Rust、Go
- 提供 GitHub Actions、本地 CLI、git hooks 与 --receipts 审计日志

## 适用场景

- 在 CI 中自动评论 AI 生成的 PR 里未经请求的改动
- agent 改完代码后在本地扫描工作区或提交区间
- 回溯检查最近历史中已混入的 agent 改动

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: **Finds the things an AI-written pull request changed that nobody asked for: rewritten test expectations, dropped ch
> L11: One file. No dependencies. No account, no API key, and no model reading your code.
> L89: It installs the agent skill, and hooks for Git and for the agents it finds on your machine. When the agent finishes

## 星数曲线

```mermaid
xychart-beta
    title "rossbuckley/tookliberties 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 5 --> 14
    line [6, 10, 13, 13]
```

2026-12-25 6 → 2026-12-29 13（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `82e0bb67adbc` · [字段定义](../../DATASET.md)*
