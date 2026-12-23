# init-co-jp/diff-tour

⭐ 392 · Go · MIT · 推送 2026-12-14 · [GitHub](https://github.com/init-co-jp/diff-tour) · 组织维护

**给读代码的开发者：把 git diff 变成 LLM 撰写的引导式 TUI 导览**

一个只读的终端 TUI 工具，用 git archive/diff/log 导出仓库的两个提交快照到缓存目录，在其中以受限的只读权限启动用户已登录的 LLM 命令行工具（Claude Code、Codex CLI、Gemini CLI、OpenCode 2、Copilot CLI 或 Pi），按固定提示词生成一份 JSON 格式的 tour，校验文件与行号引用后以两键翻页呈现：变更目的、阅读顺序、评审问题（先猜答案再看答案）与判定标准。tour 本身不发网络请求、无服务器、不采集遥测；每次生成需 2-5 分钟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 只读保证由传给各 LLM 工具的命令行 flags 强制执行，而非仅靠提示词（如 Claude Code 仅留 Read/Grep/Glob）
- 通过 .gitignore 排除的文件（如 .env）永不导出，导出目录在生成后删除
- 校验 tour 中的文件/行号引用，错误自动回传 LLM 修复（至多两次）
- 面向资深工程师视角的评审知识以日语收集于 internal/generate/lessons，每次生成前由 LLM 读取

## 适用场景

- 入职新团队时跟着导览理解分支上的改动
- 自学阅读代码改动时练习评审视角并核对答案
- 在不改动工作区的前提下了解一个变更的设计取舍

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L20: You need git and one of Claude Code, Codex CLI, Gemini CLI, OpenCode 2, Copilot CLI or Pi, signed in.
> L51: `tour` turns a git change into a guided tour you step through with two keys, **→** and **←**. The tour shows what a
> L60: The tour is written by an LLM you already use: Claude Code, Codex CLI, Gemini CLI, OpenCode, Copilot CLI or Pi. `to

## 星数曲线

```mermaid
xychart-beta
    title "init-co-jp/diff-tour 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23"]
    y-axis "stars" 377 --> 393
    line [378, 379, 382, 383, 384, 385, 386, 387, 388, 389, 391, 392, 392]
```

2026-11-24 378 → 2026-12-23 392（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f4c26d5bc500` · [字段定义](../../DATASET.md)*
