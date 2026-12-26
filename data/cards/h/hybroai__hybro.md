# hybroai/hybro

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/hybroai/hybro) · [官网](https://hybro.ai) · 组织维护

**面向开发者的多 Agent 互操作平台：连接、协调与审查 AI agent**

开源的 agent 互操作性基础设施：基于 A2A 协议实现本地与远程 agent 间协议无关的消息路由，开发者可部署、协调并检查自主 agent 集群。技术栈为异步 FastAPI 后端加 Next.js 仪表盘，提供实时 SSE 消息流、多 agent 回合时间线、A2A Agent Inspector、执行房间管理与检查规则（Allow/Deny/Ask）。单镜像容器内含 UI、API、MCP 网关、MongoDB 及五个内置 agent；模型提供方需在浏览器中配置，未配置时仅 Echo Agent 与 MCP 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Agent2Agent (A2A) 开放协议的标准化 agent 间通信
- 单镜像运行 UI、API、MCP 网关、MongoDB 与内置 agent
- 实时 SSE 流式消息与交互式 A2A Agent Inspector
- 检查规则与 Inbox 人工审批：客户端会话步骤需 owner 批准

## 适用场景

- 让独立构建的多个 agent 组队协作完成多步任务
- 通过 MCP 客户端（Claude Code/Cursor 等）接入 agent 网络
- 将 Hybro 部署到服务器并经反向代理统一管理 agent 访问

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: Hybro AI is open-source interoperability infrastructure for AI agents. It lets independently built local and remote
> L23: Hybro AI allows developers and teams to deploy, coordinate, and inspect clusters of autonomous AI agents. Powered b

## 星数曲线

```mermaid
xychart-beta
    title "hybroai/hybro 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-26"]
    y-axis "stars" 19 --> 27
    line [20, 23, 25, 26, 26]
```

2026-11-27 20 → 2026-12-26 26（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e5c5dacd9cb7` · [字段定义](../../DATASET.md)*
