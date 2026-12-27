# hybroai/hybro

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/hybroai/hybro) · [官网](https://hybro.ai) · 组织维护

**开源 AI 代理互操作平台：连接本地与远程代理协作**

Hybro AI 是面向开发者与团队的开源代理互操作基础设施：基于异步 FastAPI 后端与 Next.js 仪表盘，围绕 Agent2Agent（A2A）协议实现独立构建的本地与远程代理间的消息路由、协作执行与实时检查。单个容器镜像包含 UI、API、MCP 网关、MongoDB 与五个内置代理，浏览器中完成模型提供方配置；支持执行房间编组、SSE 流式消息、检查规则（Allow/Deny/Ask）与客户端 token 鉴权，可自托管并经反向代理部署到服务器。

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

- 基于 Agent2Agent（A2A）协议的标准化代理间通信与消息路由
- 单镜像容器运行 UI、API、MCP 网关、MongoDB 与五个内置代理
- MCP 网关提供 Claude Code、Cursor、Codex、VS Code 等客户端接入片段
- 检查规则与 Inbox 人工审批控制代理调用

## 适用场景

- 把本地设备代理与云端代理服务接入同一网络协同完成多步任务
- 通过 MCP 从 Claude Code/Cursor 等客户端向代理发送工作
- 团队内按子网（子网）分组注册与管理自有 A2A 代理

## 场景标签

`多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: Hybro AI is open-source interoperability infrastructure for AI agents. It lets independently built local and remote
> L23: Hybro AI allows developers and teams to deploy, coordinate, and inspect clusters of autonomous AI agents. Powered b
> L27: - **Native Agent Interoperability**: Built around the open Agent2Agent (A2A) protocol for standardized inter-agent 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9a2ff89ccd85` · [字段定义](../../DATASET.md)*
