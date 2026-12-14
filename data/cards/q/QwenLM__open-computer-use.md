# QwenLM/open-computer-use

⭐ 369 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/QwenLM/open-computer-use) · 组织维护 · 中文 README

**为 AI agent 提供桌面/浏览器控制能力的 MCP 运行时与 SDK**

从 Qwen Code 中提取的 0.28 开发快照，包含原生桌面驱动（cua-driver）、TypeScript 与 Python SDK、常驻 JavaScript MCP 服务器及 Chrome 扩展，可脱离 Qwen Code 独立运行。通过操作系统辅助功能 API 控制 macOS、Linux（X11/XWayland）与 Windows 桌面；浏览器使用需安装扩展与原生消息主机。任何 stdio MCP 客户端可在构建后接入，MCP 服务器提供 js 与 js_reset 工具并预载 cua API 文档。不支持原生 Wayland，Windows 浏览器注册未实现，快照存在未解决的 macOS 原生崩溃调查。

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

- 桌面驱动 + TS/Python SDK + MCP 服务器 + Chrome 扩展多组件结构
- 通过辅助功能 API 控制 macOS、Windows、Linux X11/XWayland
- 任意 stdio MCP 客户端可配置接入，服务器预载 cua API 文档
- 各组件独立版本号，包名与扩展标识对现有消费者保持不变

## 适用场景

- 让 AI agent 通过 MCP 控制桌面应用与浏览器完成任务
- 为自建 agent 接入计算机使用（computer use）能力
- 基于 SDK 开发自己的桌面自动化工具

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Computer Use and Browser Use runtimes for AI agents. This repository contains
> L61: The server provides `js` and `js_reset`. Its JavaScript session preloads `cua`
> L63: normal permissions. Browser Use additionally needs the

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/open-computer-use 星数(近 20 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 316 --> 373
    line [321, 320, 321, 322, 323, 326, 325, 327, 328, 332, 334, 336, 337, 338, 339, 342, 351, 358, 363, 369]
```

2026-11-15 321 → 2026-12-14 369（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `a2e4c4f3e4ff` · [字段定义](../../DATASET.md)*
