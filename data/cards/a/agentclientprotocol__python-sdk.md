# agentclientprotocol/python-sdk

⭐ 355 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/agentclientprotocol/python-sdk) · [官网](https://agentclientprotocol.github.io/python-sdk/) · 组织维护

**ACP 协议 Python SDK：构建 ACP agent 与客户端**

Agent Client Protocol 的 Python SDK，面向构建 ACP agent 与客户端的开发者。提供生成的 Pydantic 模型与基于 stdio、Streamable HTTP、WebSocket 的 asyncio 传输层；HTTP/WebSocket 传输需安装 http extra。文档覆盖连接 Zed、Toad 等编辑器的 Quickstart、协议扩展方法、实验性 v2 运行时与双栈路由器。要求 Python 3.10–3.15，通过 PyPI 或 uv 安装，开发流程含 make 格式化、类型检查与 pytest 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成式 Pydantic 模型与 asyncio 传输（stdio/HTTP/WebSocket）
- 支持连接 Zed、Toad、Lody、T3 Code 等 ACP 客户端
- 含实验性协议 v2 运行时与双栈 AgentProtocolRouter

## 适用场景

- 为自己的 agent 实现 ACP 协议接入
- 用 Python 以编程方式驱动 ACP agent
- 在 Web 传输上部署 ACP 服务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: Python SDK for building Agent Client Protocol (ACP) agents and clients, with generated Pydantic models and asyncio 
> L46: - Quickstart — Connect your agent to Zed, Toad, Lody, or T3 Code, or drive agents programmatically.

## 星数曲线

```mermaid
xychart-beta
    title "agentclientprotocol/python-sdk 星数(近 13 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-27", "2026-11-30"]
    y-axis "stars" 340 --> 356
    line [341, 342, 343, 344, 341, 346, 347, 348, 349, 352, 354, 355, 355]
```

2026-10-28 341 → 2026-11-30 355（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a44aa7763bf3` · [字段定义](../../DATASET.md)*
