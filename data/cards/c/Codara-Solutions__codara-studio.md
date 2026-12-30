# Codara-Solutions/codara-studio

⭐ 98 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Codara-Solutions/codara-studio) · [官网](https://studio.codarasolutions.com) · 组织维护

**开发者的 AI 编码 agent 桌面统一控制台**

一个 Electron 桌面应用，把多个编码 agent CLI（Claude Code、Codex、Grok、Pi 等）汇入同一窗口，用本机已装的 CLI 与已有账号运行。提供 Chat/Terminal 双视图、任务看板（以 .codara/verify.json 检查通过才置 Done）、变更评审、Git/GitHub 集成、内置浏览器供 agent 通过 MCP 操作、SSH 远程工作区、手机伴侣 App 与定时/触发自动化。macOS 与 Windows 提供安装包，Linux 需从源码构建；部分视图因 agent 或系统而受限，如 Windows 上 Chat 为只读。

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

- 一个窗口并排运行 Claude Code、Codex、Grok、Pi、Oh My Pi、Antigravity 六个 agent CLI
- 任务看板以仓库内 .codara/verify.json 检查通过作为 Done 判定
- 内置浏览器经 MCP server 供 agent 点击、输入、截图并读取 console/network
- 支持 Git worktree 并行任务、SSH+tmux 远程会话与手机伴侣 App

## 适用场景

- 同时管理多个 AI 编码 agent 会话而不切换窗口
- 用看板给 agent 派任务并以仓库检查验收结果
- 通过 SSH 在远程机器上保持 agent 长时间运行
- 在手机上跟进 agent 运行、终端和 PR

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  The desk for your coding agents.
> L31: Studio runs the agent CLIs installed on your computer with the accounts you

## 星数曲线

```mermaid
xychart-beta
    title "Codara-Solutions/codara-studio 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 69 --> 100
    line [71, 84, 97, 96, 97, 98, 98]
```

2026-12-16 71 → 2026-12-30 98（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4bdfa5878f5c` · [字段定义](../../DATASET.md)*
