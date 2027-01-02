# Muvon/octoweb

⭐ 137 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Muvon/octoweb) · [官网](https://octoweb.xyz) · 个人维护

**键盘优先的 macOS AI 浏览器，内建助手侧栏与 MCP 服务器**

基于 WebKit 与 Rust 构建的 macOS 浏览器（需 macOS 13+），不使用 Electron 或 Chromium。核心机制：以键盘快捷键驱动标签、搜索、命令面板；AI 助手以内建侧栏形式运行在本地 octomind agent 服务器上，回答流式输出；浏览器内运行 MCP 服务器（localhost:3434/mcp），提供 47 个工具供 Claude Code 等任何 MCP 客户端控制浏览器。助手需先配置模型来源（Octomind hub 付费积分、自有 API key 或本地模型服务器）。另含隔离工作区、邮件、日历、笔记、任务、终端等面板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内建 AI 侧栏，通过本地 octomind agent 服务器以 WebSocket 通信
- 浏览器内运行 MCP 服务器，47 个工具供外部 AI 客户端驱动浏览器
- 键盘优先导航：命令面板模糊搜索、快捷键映射可配置
- 隔离工作区：独立 WebKit 数据存储、标签、历史与 AI 会话

## 适用场景

- 让 Claude Code 等 MCP 客户端代为操作浏览器完成浏览与内容提取
- 在浏览网页时用侧栏让 AI 解释或总结当前页面内容
- 选中文本后让 AI 改写、总结或翻译

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: **A macOS browser you drive from the keyboard, with an AI assistant in a sidebar and an MCP server your own AI tools
> L17: Most browsers are built around the mouse. Octoweb is built around the keyboard: tabs, search, the assistant, mail, 
> L23: 2. **AI assistant built in** — A sidebar, not an extension and not a tab. It runs on octomind, an agent server on y

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octoweb 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-24", "2027-01-02"]
    y-axis "stars" 136 --> 150
    line [137, 149, 148, 145, 144, 140, 139, 138, 137, 137]
```

2026-12-04 137 → 2027-01-02 137（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f40a295fbe83` · [字段定义](../../DATASET.md)*
