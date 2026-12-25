# plasmate-labs/plasmate

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/plasmate-labs/plasmate) · [官网](https://docs.plasmate.app) · 组织维护

**面向 agent 的浏览器引擎：HTML 转结构化语义模型**

Plasmate 是以 Rust 编写的浏览器引擎，将 HTML 编译为 Semantic Object Model（SOM）JSON，供 LLM 直接推理，内置 V8 运行 JavaScript。提供 plasmate fetch 抓取页面、CDP 服务器（兼容 Puppeteer 子集）、AWP 原生协议服务器（v0.1 七个 wire 方法），以及通过 stdio 或带令牌的 Streamable HTTP 暴露 20+ 个 MCP 工具（抓取、提取、点击、输入、cookie、追踪等）。工作流计划支持版本化、逐步确认与类别 opt-in。安装方式包括 install.sh、Cargo、npm/PyPI/Go SDK。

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

- HTML 编译为结构化 SOM JSON，去除展示与运行时标记
- 原生 MCP 工具服务器（fetch/extract/click/type 等 20+ 工具）与 AWP v0.1 协议
- 实现文档化 CDP 子集，兼容 Puppeteer 工作流
- 工作流计划含逐步确认与 JS 求值/cookie 写入类别 opt-in

## 适用场景

- 让 Claude Desktop/Cursor 等 MCP 客户端抓取并操作网页
- 用 Puppeteer 通过 CDP 连接无头引擎执行页面流程
- 为 LLM 管道生成低噪声的结构化页面表示

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L24: Plasmate compiles HTML into a **Semantic Object Model (SOM)**, a structured
> L170: ### Run as an MCP tool server (Model Context Protocol)
> L225: ### MCP (Claude Desktop, Cursor, VS Code Copilot, Windsurf)

## 星数曲线

```mermaid
xychart-beta
    title "plasmate-labs/plasmate 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-25"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-11-26 41 → 2026-12-25 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `782679133d16` · [字段定义](../../DATASET.md)*
