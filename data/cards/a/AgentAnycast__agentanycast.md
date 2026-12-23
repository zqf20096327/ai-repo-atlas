# AgentAnycast/agentanycast

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/AgentAnycast/agentanycast) · 组织维护

**给 AI Agent 提供跨网络 P2P 互联与任务路由的基础设施**

以 sidecar 架构连接独立管理系统上的 Agent：Python/TypeScript SDK 通过 gRPC 与本地 Go daemon 通信，daemon 处理 P2P 网络、Noise_XX 加密与协议逻辑。原生实现 A2A 协议（Agent Card、Task 生命周期），提供 Direct/Anycast/HTTP Bridge 三种连接方式、按技能路由、Ed25519+W3C DID 去中心化身份、NAT 穿透，并可将 CrewAI、LangGraph、Google ADK 等框架接入为 P2P Agent。SDK 为 Apache-2.0，daemon 与 relay 为 FSL-1.1-Apache-2.0（两年后自动转 Apache-2.0）。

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

- Python 与 TypeScript SDK 共享同一 daemon、协议与网络
- 原生实现 A2A 协议，支持 MCP Tool 与 A2A Skill 映射
- Ed25519 密钥映射 W3C DID 的去中心化身份，无需证书或账号
- CrewAI/LangGraph/ADK 等框架适配器一行函数接入

## 适用场景

- 让运行在不同系统上的两个 Agent 直接互联并交换任务
- 按能力（翻译、摘要等）通过技能注册表路由到可用 Agent
- 用 Claude Desktop、Cursor 等 MCP 工具调用 P2P Agent
- 自建 relay 让跨网络或 NAT 后的 Agent 保持连接

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L22: **AgentAnycast connects agents across independently managed systems.** Start with an authorized service or a native
> L131: AgentAnycast uses a **sidecar architecture**: a thin SDK talks to a local Go daemon over gRPC. The daemon handles 
> L174: |**A2A protocol**|Native implementation of Agent Card, Task, Message, Artifact, and the full task lifecycle.|

## 星数曲线

```mermaid
xychart-beta
    title "AgentAnycast/agentanycast 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 73 --> 82
    line [80, 81, 75, 74, 74]
```

2026-11-24 80 → 2026-12-23 74（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `326cec8ef5d4` · [字段定义](../../DATASET.md)*
