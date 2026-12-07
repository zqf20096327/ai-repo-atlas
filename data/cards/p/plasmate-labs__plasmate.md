# plasmate-labs/plasmate

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/plasmate-labs/plasmate) · [官网](https://docs.plasmate.app) · 组织维护

**为 AI agent 提供网页解析的浏览器引擎，输出结构化 SOM**

Plasmate 以 Rust 编写，将 HTML 编译为 LLM 可直接推理的结构化 Semantic Object Model（SOM），内置 V8 运行 JavaScript，并实现文档化的 CDP 子集以兼容 Puppeteer 工作流。原生支持 MCP 与 AWP 协议，可作为 stdio 或带令牌鉴权的 HTTP MCP 工具服务器，提供 fetch_page、extract_text、click、type_text 等工具。工作流计划版本化且有界，变更步骤需逐步确认。安装方式包括 shell 脚本、Cargo、npm/PyPI 客户端 SDK。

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

- HTML 编译为结构化 SOM JSON，去除呈现与运行时标记
- 原生 MCP 工具服务器（stdio 与 Streamable HTTP）及 AWP v0.1 协议
- 实现文档化 CDP 子集，可通过 puppeteer-core 连接
- 有界工作流执行，变更步骤需 --confirm-step 审批

## 适用场景

- 让 MCP 客户端（Claude Desktop/Cursor 等）抓取网页并获得结构化内容
- 用 Puppeteer 通过 CDP 端口驱动无头浏览器执行页面操作
- 为 agent 流水线提供低 token 的页面区域与可交互元素清单

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The browser engine for agents.
> L24: Plasmate compiles HTML into a **Semantic Object Model (SOM)**, a structured
> L105: ### Run as an MCP tool server (Model Context Protocol)
> L167: ## For AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "plasmate-labs/plasmate 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-23", "2026-11-29", "2026-12-07"]
    y-axis "stars" 37 --> 43
    line [38, 39, 40, 41, 42, 42]
```

2026-11-07 38 → 2026-12-07 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `6f6afc14da16` · [字段定义](../../DATASET.md)*
