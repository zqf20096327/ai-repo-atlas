# QwenLM/open-computer-use

⭐ 401 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/QwenLM/open-computer-use) · 组织维护 · 中文 README

**为 AI agent 提供桌面与浏览器控制的 MCP 服务与 SDK**

从 Qwen Code 提取的开发快照，包含原生桌面驱动（cua-driver）、TypeScript 与 Python SDK、常驻 JavaScript MCP 服务器及 Chrome 扩展，可脱离 Qwen Code 独立运行。桌面控制基于操作系统无障碍 API，支持 macOS、Windows 与 Linux X11/XWayland，原生 Wayland 不受支持；浏览器控制需配合 Chrome 扩展与 native messaging host。通过 stdio MCP 接入任意客户端，需从源码构建（Node.js 22、Rust、Python 3、C/C++ 编译器），README 声明存在未解决的 macOS 原生崩溃问题，npm 发布包尚未上线。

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

- 提供 cua-driver 桌面运行时、TS/Python SDK、MCP 服务器与 Chrome 扩展
- 基于操作系统无障碍 API 控制 macOS/Windows/Linux(X11)
- MCP 服务器提供 js 与 js_reset 工具，预加载 cua 与 API 文档
- 与 Qwen Code 保持包名与可执行文件名兼容

## 适用场景

- 让 MCP 客户端或 agent 控制本机桌面操作
- 为 agent 集成浏览器自动化能力
- 基于 SDK 自行开发桌面控制功能

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Computer Use and Browser Use runtimes for AI agents. This repository contains
> L51: After building, configure any stdio MCP client with the absolute Node executable
> L61: The server provides `js` and `js_reset`. Its JavaScript session preloads `cua`

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/open-computer-use 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 328 --> 406
    line [334, 336, 337, 338, 339, 342, 351, 358, 363, 369, 372, 376, 377, 374, 376, 380, 382, 384, 389, 390, 392, 399, 400, 400]
```

2026-12-03 334 → 2027-01-02 400（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7c7648b2fe28` · [字段定义](../../DATASET.md)*
