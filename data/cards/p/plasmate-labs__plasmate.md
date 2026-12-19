# plasmate-labs/plasmate

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/plasmate-labs/plasmate) · [官网](https://docs.plasmate.app) · 组织维护

**面向 agent 的浏览器引擎：HTML 转结构化 SOM 输出**

用 Rust 编写的无头浏览器引擎，将 HTML 编译为 LLM 可直接推理的 Semantic Object Model（SOM）JSON，去除表现层与运行时标记以降低输出体积；通过内嵌 V8 运行 JavaScript，并实现文档化的 CDP 子集以兼容 Puppeteer 工作流。以原生 CLI 形式提供 fetch、CDP/AWP 服务与 MCP 工具服务器（含页面交互、截图、cookie、trace 等 20+ 工具），发布于 crates.io、npm、PyPI。注意 v0.5.1 二进制缺 agent-run 子命令，需从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTML 编译为结构化 SOM JSON，供 LLM 直接推理
- 原生 MCP（stdio 与带 token 的 Streamable HTTP）和 AWP 协议支持
- 文档化 CDP 子集兼容 Puppeteer（puppeteer-core）连接
- MCP 工具覆盖 fetch/抽取/会话交互/cookie/trace 等 20+ 操作

## 适用场景

- 给 AI agent 提供结构化的网页读取与交互能力
- 用 puppeteer-core 连接其 CDP 端口执行页面操作
- 在 Claude Desktop/Cursor/VS Code Copilot/Windsurf 中作为 MCP 工具接入
- 按 robots.txt 策略与有界 ARD 目录做合规抓取评估

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The browser engine for agents.
> L24: Plasmate compiles HTML into a **Semantic Object Model (SOM)**, a structured
> L131: ### Run as an MCP tool server (Model Context Protocol)

## 星数曲线

```mermaid
xychart-beta
    title "plasmate-labs/plasmate 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-29", "2026-12-19"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 42]
```

2026-11-20 40 → 2026-12-19 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e08d0f12c7ca` · [字段定义](../../DATASET.md)*
