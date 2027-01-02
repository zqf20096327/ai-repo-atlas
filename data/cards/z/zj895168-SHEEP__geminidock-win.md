# zj895168-SHEEP/geminidock-win

⭐ 9 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/zj895168-SHEEP/geminidock-win) · 个人维护 · 中文 README

**把 Gemini 网页版变成 Windows 后台 MCP 子代理服务器**

单文件 Node.js 的 Windows MCP 子代理服务器，通过本机回环 Chrome DevTools Protocol（127.0.0.1:9229）驱动一个独立 Chrome/Edge 实例，操作已登录的 Gemini 网页版会话，向 MCP 客户端暴露 4 个工具：状态检查、启动浏览器、发送提示词、多轮追问。回复还原为 Markdown 可落盘，网页生图经离屏 canvas 导出原图。零第三方依赖、仅监听回环地址；要求 Windows 10/11、Node.js 22+ 和本机已装 Chrome 或 Edge。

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

- 零第三方依赖的单文件 server.mjs，仅需 Node.js 22+ 原生 fetch 与 WebSocket
- 暴露 4 个 MCP 工具：状态检查、启动浏览器、后台提问、多轮追问
- Gemini 网页端生图经离屏 canvas 自动导出全分辨率原图
- 独立 Chrome Profile 后台静默运行，仅监听本机回环地址

## 适用场景

- 把联网调研、批量提示词扩写等任务后台卸载给 Gemini 网页版配额
- 在 Claude Code / Cursor 等 MCP 客户端中接入 Gemini 网页版作为第二算力
- 将 Gemini 网页生成的图片批量导出高清原图到本地

## 场景标签

`图像生成` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: **GeminiDock-Win** 是一个单文件、**零第三方依赖**的 Windows 后台 **MCP (Model Context Protocol) 子代理服务器**。它通过本机回环 Chrome DevTools Pr
> L24: - **真正零第三方依赖**：单文件 `server.mjs`，仅使用 Node.js 22+ 原生 `fetch` 与 `WebSocket`，无需 `npm install`、无需 Python、无需编译。
> L83: claude mcp add --transport stdio --scope user geminidock -- node "C:\path\to\geminidock-win\server.mjs"

## 星数曲线

```mermaid
xychart-beta
    title "zj895168-SHEEP/geminidock-win 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 6, 7, 9, 9]
```

2026-12-16 3 → 2027-01-02 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `5ed7779ad542` · [字段定义](../../DATASET.md)*
