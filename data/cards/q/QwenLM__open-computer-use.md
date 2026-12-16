# QwenLM/open-computer-use

⭐ 376 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/QwenLM/open-computer-use) · 组织维护 · 中文 README

**为 AI agent 提供的桌面/浏览器控制 MCP 运行时**

从 Qwen Code 中抽取的 0.28 开发快照，包含原生桌面驱动（cua-driver）、TypeScript 与 Python SDK、持久化 JavaScript MCP 服务器和 Chrome 扩展，可独立于 Qwen Code 运行。通过操作系统辅助功能 API 控制 macOS、Windows 和 Linux X11/XWayland 桌面，MCP 服务器向任意 stdio 客户端提供 js 会话并预加载 cua API 文档。从源码构建需 Node.js 22、Rust、Python 3 与平台 C/C++ 工具链；原生 Wayland 与 Windows 浏览器注册暂不支持，且存在未解决的 macOS 原生崩溃问题，发布资产尚未公开。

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

- 桌面驱动 + TS/Python SDK + MCP 服务器 + Chrome 扩展的组件集合
- 基于操作系统辅助功能 API 控制 macOS/Linux/Windows
- 任意 stdio MCP 客户端可通过 JSON 配置接入
- Apache-2.0 为主，组件采用 MIT 与 MPL-2.0

## 适用场景

- 让 MCP 兼容的 AI agent 操控本地桌面完成操作任务
- 为自研 agent 接入桌面与浏览器控制能力
- 基于 SDK 构建计算机使用类自动化流程

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Computer Use and Browser Use runtimes for AI agents. This repository contains
> L6: the native desktop driver, TypeScript and Python SDKs, a persistent JavaScript
> L7: MCP server, and the Chrome extension. They can run independently of Qwen Code.

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/open-computer-use 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 315 --> 381
    line [320, 321, 322, 323, 326, 325, 327, 328, 332, 334, 336, 337, 338, 339, 342, 351, 358, 363, 369, 372, 376]
```

2026-11-17 320 → 2026-12-16 376（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `c67d63418cb1` · [字段定义](../../DATASET.md)*
