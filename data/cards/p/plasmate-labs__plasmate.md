# plasmate-labs/plasmate

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/plasmate-labs/plasmate) · [官网](https://docs.plasmate.app) · 组织维护

**面向 agent 的浏览器引擎：HTML 输入，输出结构化 SOM**

Rust 编写的浏览器引擎，将 HTML 编译为可被 LLM 直接推理的 Semantic Object Model（SOM）JSON，内嵌 V8 运行 JavaScript，实现文档化的 CDP 子集以兼容 Puppeteer 工作流。原生提供 MCP 工具服务器（fetch、extract、交互、cookie、trace 等）与 AWP v0.1 协议，支持有状态工作流及逐步确认的变更审批。安装方式为 shell 脚本或 Cargo；npm/PyPI 包为客户端 SDK，不含原生可执行文件。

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
- 原生 MCP 工具服务器，支持 stdio 与带令牌鉴权的 Streamable HTTP
- 实现文档化 CDP 子集，可被 Puppeteer 连接
- AWP v0.1 七个线协议方法与版本化、需逐步确认的工作流计划

## 适用场景

- 为 AI agent 管线提供结构化网页读取与交互工具
- 通过 MCP 将网页抓取与操作接入 Claude Desktop/Cursor 等客户端
- 用 Puppeteer 兼容的 CDP 服务运行浏览器自动化
- 以受限工作流执行带审批的多步页面操作

## 场景标签

`浏览器自动化` `网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The browser engine for agents.
> L24: Plasmate compiles HTML into a **Semantic Object Model (SOM)**, a structured
> L105: ### Run as an MCP tool server (Model Context Protocol)
> L169: Plasmate is purpose-built for AI agent pipelines. Several ways to wire it in:

## 星数曲线

```mermaid
xychart-beta
    title "plasmate-labs/plasmate 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-23", "2026-11-29", "2026-12-10"]
    y-axis "stars" 38 --> 43
    line [39, 40, 41, 42, 42]
```

2026-11-11 39 → 2026-12-10 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 low · 依据 README sha `5fb60c4c7ddb` · [字段定义](../../DATASET.md)*
