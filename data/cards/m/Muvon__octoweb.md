# Muvon/octoweb

⭐ 139 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Muvon/octoweb) · [官网](https://octoweb.xyz) · 个人维护

**键盘优先的 macOS AI 浏览器，内置 AI 侧边栏与 MCP 服务**

基于 WebKit 与 Rust 的 macOS 浏览器，以键盘操作为核心：所有动作提供快捷键、命令面板模糊搜索标签与历史。AI 部分通过本地 octomind agent 服务器驱动侧边栏对话、划词解释、内联改写与后台浏览模式学习；浏览器内运行 MCP 服务器（localhost:3434/mcp）暴露 40 余个工具供 Claude Desktop 等 MCP 客户端控制浏览、邮件、日历与任务。AI 需自备 API key（如 OpenRouter），默认不主动学习。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AI 侧边栏与划词/内联 AI 编辑，经本地 octomind 服务器流式输出
- 浏览器内运行 MCP 服务器，暴露 40 余个工具供外部 AI 客户端控制
- A2UI v1.0：agent 经 render_ui 工具在侧边栏内渲染交互界面
- 隔离工作区、私有标签、命令面板与页面全文记忆

## 适用场景

- 用键盘快捷键完成浏览器导航、标签与历史检索
- 让 Claude Desktop 等 MCP 客户端代理操作网页浏览与内容提取
- 在浏览器侧边栏就当前页面提问、总结、翻译或改写文本
- 在同一浏览器中隔离管理邮件、日历与任务面板

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L17: Most browsers are built around the mouse. Octoweb is built around the keyboard — and around the idea that your brow
> L25: 3. **MCP server inside the browser** — Your AI tools can actually *drive* the browser. Octoweb runs an MCP server o
> L79: octomind is a plug-and-play AI agent runtime. You install it once, point it at an API key, and get a fully configur

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octoweb 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 133 --> 150
    line [143, 144, 134, 138, 140, 138, 139, 138, 139, 137, 149, 148, 145, 144, 140, 139]
```

2026-11-18 143 → 2026-12-17 139（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3bdc2136e6c1` · [字段定义](../../DATASET.md)*
