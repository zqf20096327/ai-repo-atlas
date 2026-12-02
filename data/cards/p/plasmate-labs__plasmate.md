# plasmate-labs/plasmate

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/plasmate-labs/plasmate) · [官网](https://docs.plasmate.app) · 组织维护

**面向 agent 的浏览器引擎：HTML 转结构化 SOM 供 LLM 使用**

Plasmate 用 Rust 实现一个面向 agent 的浏览器引擎，将 HTML 编译为 Semantic Object Model（SOM）结构化 JSON，供 LLM 直接推理；通过内嵌 V8 运行 JavaScript，并实现一个有文档的 CDP 子集以支持 Puppeteer 工作流。提供原生 CLI（fetch/serve/agent-run/mcp 子命令）、原生 MCP 与 AWP 协议服务器，以及 npm/PyPI 客户端 SDK（不捆绑原生引擎）。带逐步确认的工作流执行机制与 robots.txt 策略评估工具。Apache-2.0 许可。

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

- HTML 编译为 SOM JSON，去除展示与运行时标记
- 原生 MCP 工具服务器：页面抓取、交互、cookie、trace、截图等约 25 个工具
- 实现有文档的 CDP 子集，可被 Puppeteer 连接（puppeteer-core）
- 带版本与边界约束的 agent 工作流：变更步骤需 --confirm-step 审批

## 适用场景

- 为 LLM agent 提供结构化的网页内容与可交互元素
- 通过 MCP 接入 Claude Desktop/Cursor 等 client 做网页读取与操作
- 用 Puppeteer 兼容接口驱动无头浏览器流程
- 以审批制工作流执行有状态的多步网页任务

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The browser engine for agents.
> L24: Plasmate compiles HTML into a **Semantic Object Model (SOM)**, a structured
> L105: ### Run as an MCP tool server (Model Context Protocol)

## 星数曲线

```mermaid
xychart-beta
    title "plasmate-labs/plasmate 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-23", "2026-11-29", "2026-12-02"]
    y-axis "stars" 37 --> 43
    line [39, 38, 39, 40, 41, 42, 42]
```

2026-10-30 39 → 2026-12-02 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `32acbefff9c6` · [字段定义](../../DATASET.md)*
