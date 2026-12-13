# QwenLM/open-computer-use

⭐ 363 · Rust · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/QwenLM/open-computer-use) · 组织维护 · 中文 README

**面向 AI agent 的桌面/浏览器控制 MCP 服务与 SDK**

从 Qwen Code 迁出的开发快照（0.28），提供原生桌面驱动、TypeScript 与 Python SDK、持久化 JavaScript MCP 服务器及 Chrome 扩展，供 Qwen Code 或任意 AI agent 通过系统无障碍 API 控制 macOS、Linux 与 Windows 桌面及浏览器。各组件可独立于 Qwen Code 运行，需从源码构建（Node.js 22+、Rust、Python 3、C/C++ 编译器），原生 Wayland 与 Windows 浏览器注册尚不支持，快照存在未解决的 macOS 原生崩溃调查。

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

- 桌面驱动 + TS/Python SDK + 持久化 JS MCP 服务器 + Chrome 扩展多组件组合
- 通过操作系统无障碍 API 控制 macOS、Windows 与 Linux X11/XWayland 桌面
- MCP 服务器提供 js/js_reset，JavaScript 会话预加载 cua 及 API 文档
- 可独立于 Qwen Code 运行，适配任意 stdio MCP 客户端

## 适用场景

- 让支持 MCP 的 AI agent 操作桌面应用与浏览器
- 为自动化 agent 集成 TypeScript 或 Python SDK
- 自建计算机使用运行时并参与上游开发

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Computer Use and Browser Use runtimes for AI agents. This repository contains
> L6: the native desktop driver, TypeScript and Python SDKs, a persistent JavaScript
> L22: |Persistent JavaScript MCP server|@qwen-code/node-repl-mcp|0.31.0|

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/open-computer-use 星数(近 20 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 316 --> 367
    line [320, 321, 320, 321, 322, 323, 326, 325, 327, 328, 332, 334, 336, 337, 338, 339, 342, 351, 358, 363]
```

2026-11-14 320 → 2026-12-13 363（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6fb355c0fea2` · [字段定义](../../DATASET.md)*
