# Muvon/octoweb

⭐ 139 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Muvon/octoweb) · [官网](https://octoweb.xyz) · 个人维护

**macOS 键盘优先 AI 浏览器：侧边栏助手与 MCP 驱动浏览**

基于 WebKit 与 Rust 的 macOS 浏览器，围绕键盘操作设计：命令面板模糊搜索、页面全文记忆、私有标签、多工作区隔离（独立 WebKit 数据存储）、邮件/日历/任务/终端面板、Chrome 扩展支持与广告拦截。AI 部分：侧边栏通过本地 octomind agent server 以 WebSocket 通信，支持选区提问、内联文本改写、后台浏览模式学习（默认关闭）；内置 MCP 服务器暴露 47 个工具供 Claude Desktop 等 MCP 客户端直接控制浏览器。AI 调用需自行配置 API key，数据不经浏览器出站。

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

- 内置 MCP 服务器（localhost:3434/mcp），暴露 47 个工具供 AI 客户端控制浏览器
- 侧边栏 AI 助手经本地 octomind agent server 运行，支持流式输出与 A2UI v1.0 界面渲染
- 多工作区隔离：独立标签、历史、AI 会话与 WebKit 数据存储
- 支持 Chrome Web Store 扩展、页面全文记忆搜索与后台主动学习（默认关闭）

## 适用场景

- 纯键盘操作浏览网页并快速检索访问过的页面内容
- 让 Claude Desktop 等 MCP 客户端自动化操作浏览器
- 在浏览器侧边栏就当前页面提问、总结或翻译选中文本
- 按工作区隔离浏览器配置并同时管理邮件、日历与任务

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Octoweb — the keyboard-first AI browser for macOS
> L9: Built on WebKit and Rust. No Electron. No Chrome. No mouse required.
> L25: 3. **MCP server inside the browser** — Your AI tools can actually *drive* the browser. Octoweb runs an MCP server o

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `89738600b393` · [字段定义](../../DATASET.md)*
