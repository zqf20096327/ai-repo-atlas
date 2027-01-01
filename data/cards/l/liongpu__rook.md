# liongpu/rook

⭐ 4 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/liongpu/rook) · 组织维护 · 中文 README

**面向 AI agent 的 Rust 沙箱无头浏览器引擎**

Rook 是从零用 Rust 实现的无头浏览器引擎（HTML5 解析器、DOM、CSS、Flex/Grid 布局、PNG/SVG/PDF 1.4 渲染），针对 AI agent、自动化抽取、MCP 工作流与确定性测试场景，以替代完整 Chromium/Firefox 实例的方式降低内存与 CPU 占用。内置 stdio MCP 服务器（32 个工具）、布局感知的隐藏文本/提示注入过滤、AES-256-GCM 加密持久 profile，提供 CLI、Python 与 TypeScript SDK。README 提供 macOS/Linux/Windows 预编译二进制、Docker 与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 stdio MCP 服务器，支持 32 个原生工具（兼容 2024-11-05 旧协议 22 工具）
- 布局感知的提示注入过滤，过滤 6 类隐藏文本向量并输出 hidden_text_signals
- 每页面隔离于独立 V8 isolate 与 OS 进程沙箱（macOS Seatbelt/Linux Landlock/Windows AppContainer）
- 提供 Python 与 TypeScript 零依赖 SDK 及 CLI 守护进程

## 适用场景

- 让 AI agent 通过 MCP 工具抓取网页并输出 Markdown/结构化元数据
- 在资源受限环境下运行大规模自动化网页抽取
- 对页面内容做提示注入向量的过滤与审计
- 确定性网页测试与 PDF/SVG 渲染导出

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L30: **Rook** is a headless, OS-sandboxed browser engine built from scratch in Rust with V8 for JavaScript and WebAssemb
> L191: Rook ships with a built-in stdio MCP server supporting both **`2025-11-25` (32 tools)** and legacy **`2024-11-05` 

## 星数曲线

```mermaid
xychart-beta
    title "liongpu/rook 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `51fa63ca80e6` · [字段定义](../../DATASET.md)*
