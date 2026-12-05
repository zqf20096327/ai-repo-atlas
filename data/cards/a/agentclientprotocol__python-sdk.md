# agentclientprotocol/python-sdk

⭐ 357 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/agentclientprotocol/python-sdk) · [官网](https://agentclientprotocol.github.io/python-sdk/) · 组织维护

**构建 ACP 协议 agent 与客户端的 Python SDK**

面向 Agent Client Protocol（ACP）的官方 Python SDK，用于构建 ACP agent 和客户端。内置生成的 Pydantic 数据模型，提供 stdio、Streamable HTTP、WebSocket 三种 asyncio 传输层；HTTP/WebSocket 传输需安装 http extra。当前 ACP v2 处于 Preview 阶段，提供双栈 AgentProtocolRouter。文档包含连接 Zed 等编辑器的 quickstart、协议特性、API 参考与迁移指南。要求 Python 3.10–3.15，通过 pip 或 uv 安装，开发流程使用 make 脚本与 pytest。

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

- 生成的 Pydantic 模型与 asyncio 传输层（stdio/Streamable HTTP/WebSocket）
- 支持 ACP v2 Preview 与双栈 AgentProtocolRouter
- 提供连接 Zed、Toad、Lody、T3 Code 的 quickstart 文档

## 适用场景

- 用 Python 构建可接入 Zed 等编辑器的 ACP agent
- 从 Python 代码驱动并测试 ACP agent
- 通过 HTTP/WebSocket 在网络环境下提供 ACP 服务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: Python SDK for building Agent Client Protocol (ACP) agents and clients, with generated Pydantic models and asyncio 
> L48: - Quickstart — Connect an agent to Zed, Toad, Lody, or T3 Code, or drive agents from Python.

## 星数曲线

```mermaid
xychart-beta
    title "agentclientprotocol/python-sdk 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 340 --> 358
    line [344, 341, 346, 347, 348, 349, 352, 354, 355, 356, 357, 357]
```

2026-11-02 344 → 2026-12-05 357（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `cc202fe2a0ae` · [字段定义](../../DATASET.md)*
