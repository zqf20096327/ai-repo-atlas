# plasmate-labs/plasmate

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/plasmate-labs/plasmate) · [官网](https://docs.plasmate.app) · 组织维护

**面向 agent 的浏览器引擎：HTML 转结构化 SOM 输出**

Rust 编写的浏览器引擎，将 HTML 编译为可供 LLM 推理的结构化 Semantic Object Model（SOM），内嵌 V8 执行 JavaScript，实现一个文档化的 CDP 子集以支持 Puppeteer 工作流。提供 CLI（fetch/compile/serve）与 MCP 工具服务器（fetch_page、click、type_text 等约 30 个工具），支持 stdio 与带 token 鉴权的 Streamable HTTP 传输。原生引擎通过 install.sh 或 cargo 安装，另提供 Node.js、Python、Go SDK；工作流计划带版本化审批与类别 opt-in 机制。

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

- HTML 编译为 SOM JSON：结构化区域、带稳定 ID 的交互元素
- 原生 MCP 与 AWP 协议，MCP 支持 stdio 与 HTTP（Bearer token）传输
- CDP 子集兼容 Puppeteer（puppeteer-core 可连接）
- 多语言 SDK：npm、PyPI、Go（go run 示例）

## 适用场景

- 给 AI agent 提供结构化网页读取与页面交互工具
- 用 Puppeteer 客户端通过 CDP 驱动无头浏览
- 将 plasmate 作为 MCP 服务器接入 Claude Desktop、Cursor 等客户端

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The browser engine for agents.
> L24: Plasmate compiles HTML into a **Semantic Object Model (SOM)**, a structured
> L172: This exposes Plasmate over stdio as MCP tools:

## 星数曲线

```mermaid
xychart-beta
    title "plasmate-labs/plasmate 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-29", "2026-12-21"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 42]
```

2026-11-22 40 → 2026-12-21 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `dfc3ce0c33ad` · [字段定义](../../DATASET.md)*
