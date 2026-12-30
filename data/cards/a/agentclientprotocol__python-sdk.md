# agentclientprotocol/python-sdk

⭐ 361 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/agentclientprotocol/python-sdk) · [官网](https://agentclientprotocol.github.io/python-sdk/) · 组织维护

**构建 ACP 协议 agent 与客户端的 Python SDK**

Agent Client Protocol（ACP）的官方 Python SDK，用于构建符合该协议的 agent 与客户端。提供生成的 Pydantic 数据模型，以及 stdio、Streamable HTTP、WebSocket 三种 asyncio 传输方式；含构建 agent 与从 Python 驱动 agent 的示例、文档（Quickstart、协议特性、v2 Preview 双栈路由器、API 参考）与 uv+pre-commit 开发环境。经 PyPI 安装，要求 Python 3.10–3.15，HTTP/WebSocket 传输需安装 http extra。协议 v2 当前处于 Preview 阶段。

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

- 生成式 Pydantic 模型与 asyncio 传输（stdio/Streamable HTTP/WebSocket）
- 支持构建 agent 与从 Python 驱动 agent 两个方向
- HTTP/WebSocket 传输通过 [http] extra 提供
- 提供 Quickstart、迁移指南、示例与 pytest 测试套件

## 适用场景

- 把自研 agent 通过 ACP 接入 Zed、Toad、Lody、T3 Code 等客户端
- 从 Python 代码驱动外部 ACP agent
- 在 HTTP/WebSocket 上提供或消费 ACP 服务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: Python SDK for building Agent Client Protocol (ACP) agents and clients, with generated Pydantic models and asyncio 
> L48: - Quickstart — Connect an agent to Zed, Toad, Lody, or T3 Code, or drive agents from Python.

## 星数曲线

```mermaid
xychart-beta
    title "agentclientprotocol/python-sdk 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-30"]
    y-axis "stars" 354 --> 362
    line [355, 356, 357, 358, 359, 360, 361, 361]
```

2026-12-01 355 → 2026-12-30 361（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `30adbaa6e322` · [字段定义](../../DATASET.md)*
