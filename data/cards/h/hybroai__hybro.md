# hybroai/hybro

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/hybroai/hybro) · [官网](https://hybro.ai) · 组织维护

**连接多框架 AI agents 的互操作平台，通过 A2A/MCP 协作**

开源的 agent 互操作平台：agents 通过 A2A 协议接入，兼容 MCP 的客户端连接 Hybro，提供聊天界面、MCP 端点与 HTTP API 三种发送任务的方式，支持并行调度多个 agent、权限审批（Allow/Deny/Ask）与 Inbox 审核。以 Docker 容器形式运行，CLI 负责安装、启动、账户与 client token 管理。需 Docker（macOS/Linux，amd64/arm64）；模型 provider 为可选，未配置时仅 Echo Agent 与 MCP 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agents 经 A2A 接入，客户端经 MCP 连接
- 提供应用、MCP、API 三种发送任务的入口
- 带权限规则（Allow/Deny/Ask）与 Inbox 审批
- 内置 Echo、Weather、Story、Travel Planner、Image Generator 示例 agents

## 适用场景

- 让不同框架的 agents 在同一网络里协作完成任务
- 通过 MCP 客户端或脚本 API 调用已注册的 agents
- 在聊天中 @ 指定 agent 或让全部 agent 并行响应

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L22: Hybro connects agents across frameworks, models, and environments. Agents join
> L23: over A2A. Compatible clients reach Hybro over MCP. Hybro doesn't replace your
> L169: Point a compatible MCP client at `http://localhost:3000/mcp` with the client

## 星数曲线

```mermaid
xychart-beta
    title "hybroai/hybro 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-27"]
    y-axis "stars" 19 --> 27
    line [20, 23, 25, 26, 26]
```

2026-11-28 20 → 2026-12-27 26（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1d7bd5da1c5c` · [字段定义](../../DATASET.md)*
