# RetifyLabs/RetifyOS

⭐ 25 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/RetifyLabs/RetifyOS) · [官网](https://retifyos.org) · 组织维护

**面向开发者的开源 AI agent 运行时：持久记忆、受限工具与隔离签名**

以 TypeScript 编写、MIT 许可的 agent 运行时，将模型推理与资金执行分离：提供 OpenAI 兼容端点的模型路由、SQLite 持久记忆与作业队列、能力感知的工具注册表（含 MCP 暴露）、确定性策略内核与独立进程中的隔离签名器。支持 Solana/Stellar/Robinhood Chain 的报价审阅、模拟与精确交易审批。通过 Docker Compose 预览或 Node.js 源码构建运行，另有预售云托管版。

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

- 模型路由支持 OpenAI 兼容的自托管/本地模型，无需更改工具定义
- SQLite 支撑的持久会话、作业队列与事件，重启后可恢复
- 隔离签名器进程持有加密密钥库，一次性授权信封防重放
- 工具注册表以能力/效果/超时声明约束，并经 MCP 暴露

## 适用场景

- 让 agent 提议链上交易并由人工审阅模拟与策略检查后再批准
- 为需要长时间运行、断点恢复的 agent 搭建自托管运行时
- 以受限工具与策略引擎限制 agent 可执行的操作范围

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An open-source runtime for AI agents with durable memory, scoped tools and isolated signing.**
> L36: |**Model choice**|Route requests to hosted or local OpenAI-compatible models without changing the tool definitions.
> L42: We build tools that let developers trace an agent's decisions, limit what it can do and recover its work after an i

## 星数曲线

```mermaid
xychart-beta
    title "RetifyLabs/RetifyOS 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-27 25 → 2026-12-29 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ad5dc2d1d922` · [字段定义](../../DATASET.md)*
