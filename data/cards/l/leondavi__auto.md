# leondavi/auto

⭐ 9 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/leondavi/auto) · [官网](https://leondavi.github.io/auto/) · 个人维护

**把重复交给 AI agent 的工作流固化为一条命令的 Rust CLI 运行器**

auto 让用户把反复向 AI agent 描述的任务（整理笔记、润色文档、审查变更）写成一词命令的 flow：JSON 指向 Markdown 格式的 prompt 与 skills 约定。它调度已安装并登录的 agent CLI（Claude Code、Codex、Gemini、Copilot 等）执行，支持多文件并行（--each --jobs）、失败重试与跨 agent 回退（--fallback）、flow 链式编排与断点续跑（--then / auto resume）、成本上限与 dry-run 预览，并提供 TUI、浏览器 dashboard、GitHub Actions 用法与 agent 间任务交接。前提是本机至少装有一个 agent CLI 并登录。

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

- flow 为 JSON 文件，文件名即命令，prompt/skills 为 Markdown
- 多文件并行、失败重试、跨 agent 自动回退与 side-by-side 对比
- flow 链式编排，每步可挂 check 校验，auto resume 免重复付费续跑
- auto handover 跨 Claude/Codex/Gemini/Copilot 交接任务并核对 brief

## 适用场景

- 把重复口述给 agent 的文档润色、笔记整理固化为命令
- 批量处理上百个文件并自动重试与换 agent 回退
- 在 GitHub Actions 中以单步运行 agent 任务
- 一个 agent 会话把工作连同状态交接给另一个 agent

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L15: **auto** turns the jobs you keep giving your AI agent into one-word commands.
> L17: Tidy these notes. Review that change. Polish those docs. You explain each job once, as a *flow*: the instructions, 
> L36: You also need at least one agent CLI installed and signed in. `auto --scan` shows the ones auto can find.

## 星数曲线

```mermaid
xychart-beta
    title "leondavi/auto 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-15", "2026-12-22", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 6, 7, 9, 9]
```

2026-12-03 3 → 2026-12-31 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `ca98b23d8369` · [字段定义](../../DATASET.md)*
