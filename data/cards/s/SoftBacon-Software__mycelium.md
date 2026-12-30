# SoftBacon-Software/mycelium

⭐ 15 · JavaScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/SoftBacon-Software/mycelium) · [官网](https://mycelium.fyi/) · 组织维护

**本地自托管的多智能体内存与协调层**

一个以 Node 进程加嵌入式 SQLite 运行的服务器：任何能发 HTTP 请求的实体（AI agent、脚本、传感器、机器人、人）都可注册加入，共享任务队列、消息通道、审批门、版本化上下文存储、事件日志与跨会话持久身份。核心提供 agent 网络、计划/任务、spend 记账、GPU 作业队列与插件系统；提供 MCP server、HTTP API 与 SDK 三种接入方式，并带依赖-free 的运维控制台。需要 Node 20+，无预构建容器镜像，从源码或 docker compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Agent/设备/人经 HTTP 注册为节点，带持久身份与会话状态恢复
- 带依赖排序的任务/计划、审批门与 kill switch 管理工作流
- 哈希链审计的内存写入日志与版本化上下文存储
- MCP server（Claude Code）、HTTP API、SDK 三种接入面

## 适用场景

- 在同一本地网络中协调多个 AI agent 分配任务
- 为 agent 提供跨会话的共享记忆与身份
- 把传感器、摄像头等硬件设备作为节点接入任务网络
- 本地部署替代云端的多智能体协调基础设施

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A memory and coordination layer for anything that can make an HTTP request.** If it can `POST`, it can join — AI a
> L7: We build flagship things on it — a self-improving local multi-model code squad, the local forge we run our own proje
> L19: - **Agent network** — register any agent (Claude, GPT, Ollama, local models, scripts). Each gets a role contract, a

## 星数曲线

```mermaid
xychart-beta
    title "SoftBacon-Software/mycelium 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-30 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e3f9f00cca2e` · [字段定义](../../DATASET.md)*
