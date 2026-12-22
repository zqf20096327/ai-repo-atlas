# kuroko1t/webclaw

⭐ 23 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/kuroko1t/webclaw) · [官网](https://github.com/kuroko1t/webclaw) · 个人维护

**MCP 浏览器代理：让 Claude/Cursor 等 MCP 客户端操控真实 Chrome**

由 Chrome MV3 扩展与 MCP 服务器（npm 包 webclaw-mcp）组成的浏览器自动化工具：MCP 服务器经 WebSocket 将工具调用转发到用户真实 Chrome 中运行的扩展，内容脚本读取页面并生成带 @ref 标签的紧凑可访问性树，AI 客户端据此调用 navigate/click/type 等工具完成操作，无需像素坐标或 CSS 选择器。提供 21 个工具，覆盖页面交互、标签页管理、导航与 WebMCP 工具发现调用；支持最多 30 个服务器实例并行。安装方式为 npm/npx 运行 MCP 服务器加 Releases 下载扩展，或源码 pnpm 构建。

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

- 以 Chrome 扩展形式运行在用户真实浏览器中，复用登录会话与 cookies
- 页面理解基于 @ref 可访问性树，AI 按标签选择元素操作
- 提供 21 个 MCP 工具，含 WebMCP 页面工具发现与调用
- 自动扫描端口 18080–18109，支持最多 30 个 MCP 服务器实例并行

## 适用场景

- 让 Claude Desktop 或 Claude Code 通过对话自动化网页操作
- 在已登录的浏览器会话中由 AI 客户端代为填表、上传文件、点击
- 开发测试中批量操控页面或调用页面声明的 WebMCP 工具

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: A **WebMCP-native** browser agent that runs inside your real Chrome — control it from Claude, Cursor, and any MCP cl
> L21: WebClaw runs as a **Chrome extension**, so it sees exactly what you see — cookies, logins, extensions, and all. No 
> L114: 2. The MCP server forwards requests to the Chrome extension via WebSocket

## 星数曲线

```mermaid
xychart-beta
    title "kuroko1t/webclaw 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-23 22 → 2026-12-22 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3a7a7a6caf70` · [字段定义](../../DATASET.md)*
