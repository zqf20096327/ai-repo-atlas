# erkamyaman/sleepytoken

⭐ 2,958 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间调度已装编码代理，用剩余额度把笔记想法做成项目**

sleepytoken 是一个 CLI 编排器：夜间读取用户的代理会话、Markdown/Org/Bear/Apple Notes、TODO 注释、GitHub issues 等来源，对想法排序后由代理生成 SPEC.md，并让 PATH 上已有的编码代理（Claude Code、Codex、Gemini CLI、Grok CLI、Cursor、Copilot CLI 等）并行执行任务。它能从各代理读取用量窗口与重置时间，限额后等待重置并从 NOTES.md 接续任务，输出晨间报告与事件回放。任务在本地 git 仓库中逐次提交，修主仓库的工作在本地分支 worktree 上进行且不推送。它不自带模型，仅调度用户已登录的代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取会话/笔记/issues 等多来源并按频次排序想法
- 从各代理读取用量窗口与重置时间并据此排程
- 代理到限额后任务回队列，窗口重置后接续
- serve 命令提供仅本机监听的实时夜间运行页面

## 适用场景

- 睡眠时段用订阅剩余额度完成积压的想法和任务
- 把 Obsidian/TODO 注释里一直没动手的点子自动实现
- 让多个编码代理夜间并行处理仓库里的小修复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L37: resets is gone. sleepytoken turns that leftover into work: projects you mentioned and never started,
> L114: Where a budget is readable, sleepytoken plans with it: an agent already at its limit waits for its

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 338 --> 3196
    line [576, 761, 969, 1098, 1246, 1665, 1882, 2116, 2204, 2266, 2323, 2445, 2519, 2593, 2669, 2743, 2799, 2859, 2958]
```

2026-12-10 576 → 2026-12-30 2,958（+2,382）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5f0098df3331` · [字段定义](../../DATASET.md)*
