# Darna-Digital/reviewer

⭐ 38 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/Darna-Digital/reviewer) · [官网](https://reviewer.sh) · 组织维护

**面向工程师的 macOS 原生 AI 代码审查环境**

一个 agentic 开发环境，读取本地 Git 仓库的变更（未提交工作、分支、提交或 GitHub PR），支持在行内留评论并交给内置的 Claude Code / Codex 会话执行修复；同时提供 macOS/Linux 终端版，两端共享评论数据，全部在本地运行。Mac 版要求 Apple silicon 与 macOS 26，以签名并公证的 dmg 发布；终端版通过脚本安装并自带 Node.js。也提供 skill 让任意 coding agent 通过本地 API 服务器读取并解决评论。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 SwiftUI/AppKit Mac 应用，内置 Claude Code 与 Codex 会话
- 跨未提交变更/分支/提交/PR 的行内评论，agent 逐条解决
- 终端版支持 macOS/Linux、arm64 与 x64，可经 SSH 在服务器使用
- 本地运行，代码不外发，遥测可关闭

## 适用场景

- 审查本地未提交的改动并让 agent 修复评论
- 通过 SSH 在服务器上用终端版查看 diff 和评论
- 让 Cursor/Claude Code 等 agent 自动解决 review 评论

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Reviewer is an agentic development environment for engineers who deeply care about the quality of their work.
> L27: - **The Mac app** is a native SwiftUI/AppKit app with Claude Code and Codex
> L120: is drawn with OpenTUI. Both talk to the same local API server, which does the

## 星数曲线

```mermaid
xychart-beta
    title "Darna-Digital/reviewer 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-12-06", "2026-12-07"]
    y-axis "stars" 30 --> 39
    line [31, 36, 37, 38, 38]
```

2026-11-07 31 → 2026-12-07 38（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ebe794f5d57e` · [字段定义](../../DATASET.md)*
