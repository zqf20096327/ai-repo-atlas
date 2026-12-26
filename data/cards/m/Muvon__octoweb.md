# Muvon/octoweb

⭐ 137 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Muvon/octoweb) · [官网](https://octoweb.xyz) · 个人维护

**macOS 键盘优先浏览器：内置 AI 侧栏与供外部 Agent 驱动的 MCP 服务器**

基于 WebKit 和 Rust（无 Electron/Chromium）的 macOS 浏览器，需 macOS 13+。核心交互围绕快捷键：命令面板模糊搜索标签页与历史、页面全文记忆搜索、快速槽位固定、隔离工作区（独立 WebKit 数据存储）、私有标签页、内置广告拦截、标签页休眠、邮件/日历/笔记/任务/终端面板，并支持安装 Chrome Web Store 扩展。AI 部分：侧栏助手通过本地 octomind 代理服务器（WebSocket）运行，回答当前页面问题、内联改写文本、可选后台学习；浏览器内置 MCP 服务器（localhost:3434/mcp，47 个工具）供 Claude Code 等 MCP 客户端控制浏览器。助手需先配置模型来源（Octomind hub、自备 API key 或本地模型服务器）。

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

- 键盘优先导航：命令面板、页面内链接跟随、可自定义快捷键
- 内置 MCP 服务器（47 个工具）让外部 AI 客户端控制浏览器
- 隔离工作区：独立 WebKit 数据存储，cookie/localStorage 不互通
- 模型来源可选 Octomind hub、自备 API key 或本地模型服务器

## 适用场景

- 全程用键盘操作标签页、历史与页面链接跳转
- 在侧栏向 AI 询问、总结或翻译当前页面内容
- 让 Claude Code 等 MCP 客户端自动化操作浏览器
- 按工作区隔离不同场景的登录状态与浏览历史

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **A macOS browser you drive from the keyboard, with an AI assistant in a sidebar and an MCP server your own AI tools
> L23: 2. **AI assistant built in** — A sidebar, not an extension and not a tab. It runs on octomind, an agent server on y
> L25: 3. **MCP server inside the browser** — Your AI tools can *drive* the browser. Octoweb runs an MCP server on `localh

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octoweb 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 136 --> 150
    line [139, 138, 139, 137, 149, 148, 145, 144, 140, 139, 138, 137, 137]
```

2026-11-27 139 → 2026-12-26 137（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1862332d4c79` · [字段定义](../../DATASET.md)*
