# bulutarkan/mac-mcp

⭐ 102 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/bulutarkan/mac-mcp) · [官网](https://bulutarkan.github.io/mac-mcp/) · 个人维护

**让 AI 应用操作 Mac 的本地 MCP 服务器与菜单栏应用**

一个运行在 macOS 本地的 MCP 服务器加菜单栏应用，将 Claude、ChatGPT、Codex 等 MCP 应用接入 Mac 的应用、文件、终端和浏览器：通过 macOS Accessibility 操作系统应用的按钮与菜单，在 Safari/Chrome 中执行可见的浏览器自动化，可向 Codex、Claude Code 等 agent CLI 委派任务并回收报告，支持本地文档问答索引、定时任务与可一键回放的 Recipes。提供权限档案与可选 Server Approval；README 声明它不是沙箱，AI 读取的内容会发给对应应用的提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 macOS Accessibility 让 AI 应用操作 Notes、Finder、Mail 等系统应用
- Safari/Chrome 可见、不抢焦点的浏览器自动化
- 向 Codex、Claude Code、OpenCode 等 agent CLI 委派任务并生成报告
- 本地文档索引问答与定时任务/Recipes 回放

## 适用场景

- 让 Claude 或 ChatGPT 帮我操作 Mac 上的应用和文件
- 把任务委派给 Codex、Claude Code 等 agent 并查看执行报告
- 让 AI 读取本地合同、发票等文件夹并回答问题
- 把 AI 做过的操作保存为 Recipe 一键重放

## 场景标签

`GUI 自动化` `浏览器自动化` `编码 Agent` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Let your AI apps use your Mac.** Mac MCP is a local server and menu bar app that lets Claude, ChatGPT, Codex, Open
> L9: - **It hands off work and reports back.** Delegate a task to Codex, Claude Code, OpenCode or one of seven other agen

## 星数曲线

```mermaid
xychart-beta
    title "bulutarkan/mac-mcp 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-19", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 90 --> 103
    line [96, 91, 97, 98, 99, 100, 101, 102, 102]
```

2026-11-02 96 → 2026-12-05 102（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7c59b5ad159b` · [字段定义](../../DATASET.md)*
