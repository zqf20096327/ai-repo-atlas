# sethbang/mcp-screenshot-server

⭐ 38 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/sethbang/mcp-screenshot-server) · 个人维护

**给 AI 助手提供网页与系统截图能力的 MCP 服务器**

一个 MCP 服务器，向 Claude Desktop、Claude Code、Cursor 等 MCP 客户端暴露两个工具：take_screenshot 通过无头 Puppeteer 浏览器抓取公开网页，take_system_screenshot 调用各平台原生工具（macOS screencapture、Linux maim/scrot 等、Windows PowerShell+.NET）截取全屏、窗口或区域。网页截图默认以内联图像返回给模型，支持 SSRF 防护、路径限制、并发与超时限制等安全机制；输出路径限定在允许目录内且不覆盖已有文件。通过 npm 安装，需 Node.js 22.13+ 或 24+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个 MCP 工具：Puppeteer 网页截图与原生系统截图（全屏/窗口/区域）
- 网页捕获以内联图像返回模型，含降采样与超高裁剪处理
- 安全机制：SSRF/DNS 重绑定防护、路径遍历限制、命令注入防护、DoS 限流
- --doctor 命令探测环境并输出针对发行版的缺失工具安装命令

## 适用场景

- 让 Claude Desktop/Cursor 直接截取网页并分析内容
- 对话中让 AI 助手截取桌面、应用窗口或屏幕区域
- 为 AI 工作流提供截图保存与回传能力

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: An MCP (Model Context Protocol) server that provides AI assistants with screenshot capabilities — both web page capt
> L15: - **MCP Native** — Integrates directly with Claude Desktop, Cursor, and any MCP-compatible client
> L112: The server exposes two MCP tools:

## 星数曲线

```mermaid
xychart-beta
    title "sethbang/mcp-screenshot-server 星数(近 5 点)"
    x-axis ["2026-11-16", "2026-11-28", "2026-12-12", "2026-12-14", "2026-12-15"]
    y-axis "stars" 36 --> 39
    line [37, 38, 37, 38, 38]
```

2026-11-16 37 → 2026-12-15 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2ba5f25a226f` · [字段定义](../../DATASET.md)*
