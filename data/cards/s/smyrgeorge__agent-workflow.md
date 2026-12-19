# smyrgeorge/agent-workflow

⭐ 4 · Emacs Lisp · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/smyrgeorge/agent-workflow) · 个人维护

**在 Emacs 中以 jobs/steps 编排 issue 工作流的包**

一个 Emacs Lisp 包，把一个 issue 的工作描述为 GitHub Actions 风格的工作流：jobs、needs 依赖、并行与顺序 steps。step 可为任意解释器脚本、Emacs Lisp、内置 merge、用户问答，或 agent（在 agent-shell 会话中运行的 LLM，其权限与指令写在 Markdown 文件里）。提供每次运行的 pane 展示状态、分支、成本与日志，配 cost/token/时间预算等护栏，运行可跨 Emacs 重启恢复，命令行以 JSON 回复驱动。默认使用 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- GitHub Actions 风格的工作流定义（jobs、needs、并行、if 条件、重试、审批）
- 五类 step：脚本、elisp、内置 merge、用户问答、LLM agent
- agent 以 Markdown 文件定义权限、模型与指令，默认 Claude Code
- cost/token/时间预算与循环检测等护栏，运行可跨 Emacs 重启恢复

## 适用场景

- 在 Emacs 里按工作流自动完成一个 issue 的构建、测试、评审与合并
- 以 dry-run 检查工作流而不消耗 token
- 通过 shell 命令行把工作流运行集成进自己的脚本

## 场景标签

`工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: (`uses: merge`), or an **agent**: an LLM in an agent-shell session, its
> L24:  mode and instructions. Claude Code by default; Codex, Gemini CLI, OpenCode, Qwen Code, Copilot, Goose and Cursor
> L40: - **Driven from the shell** with one command, `bin/agent-workflow` (JSON replies): for you, your scripts, and the a

## 星数曲线

```mermaid
xychart-beta
    title "smyrgeorge/agent-workflow 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-07 3 → 2026-12-19 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c315cfab82a0` · [字段定义](../../DATASET.md)*
