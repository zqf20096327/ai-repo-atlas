# QwenLM/open-computer-use

⭐ 389 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/QwenLM/open-computer-use) · 组织维护

**供 AI Agent 控制桌面与浏览器的 MCP 运行时与 SDK**

从 Qwen Code 抽取的 Computer Use 与 Browser Use 运行时集合，包含原生桌面驱动（cua-driver）、TypeScript 与 Python SDK、常驻 JavaScript MCP 服务器及 Chrome 扩展，可独立于 Qwen Code 运行。桌面自动化通过操作系统辅助功能 API 控制 macOS、Windows 和 Linux X11/XWayland；MCP 服务器提供 js/js_reset 工具并预加载 cua API 文档。需从源码构建（Node.js 22、Rust、Python 3、C/C++ 编译器），发布安装命令尚未可用，0.28 快照存在未解决的 macOS 原生崩溃问题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 桌面驱动+TS/Python SDK+MCP 服务器+Chrome 扩展的多组件集合
- 支持 macOS、Windows、Linux X11/XWayland 桌面自动化（原生 Wayland 不支持）
- 任意 stdio MCP 客户端可接入，通过辅助功能 API 控制桌面
- 浏览器控制支持 Chrome/Chromium/Edge

## 适用场景

- 为支持 MCP 的 AI Agent 接入桌面控制能力
- 在自有应用中通过 SDK 调用 Computer Use / Browser Use 功能
- 让 Agent 自动化操作浏览器完成网页任务

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Computer Use and Browser Use runtimes for AI agents. This repository contains
> L7: MCP server, and the Chrome extension. They can run independently of Qwen Code.
> L61: The server provides `js` and `js_reset`. Its JavaScript session preloads `cua`

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/open-computer-use 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 319 --> 395
    line [325, 327, 328, 332, 334, 336, 337, 338, 339, 342, 351, 358, 363, 369, 372, 376, 377, 374, 376, 380, 382, 384, 389]
```

2026-11-25 325 → 2026-12-24 389（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5c90f913a63d` · [字段定义](../../DATASET.md)*
