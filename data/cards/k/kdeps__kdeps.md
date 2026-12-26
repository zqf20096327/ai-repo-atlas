# kdeps/kdeps

⭐ 39 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/kdeps/kdeps) · [官网](https://kdeps.com) · 组织维护

**为开发者提供 YAML 声明式 AI agent 工作流编排框架**

kdeps 将单个 workflow.yaml 文件转为可自托管的 AI agent：调度器或监听器（Telegram/Slack/Discord/WhatsApp/webhook/websocket/文件）触发运行，按 requires 顺序执行确定性步骤，agent 循环设有轮数上限，连接器回传结果。默认使用本地模型（llamafile/Ollama），支持完全离线与气隙部署；同一 YAML 可打包为容器、单二进制、可启动 ISO 或 Kubernetes 清单。以 Apache 2.0 开源，提供 brew/安装脚本/PowerShell 三种安装途径，API key 存于加密 vault。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 workflow.yaml 声明式定义工作流，git 内可审查、可跑 evals
- 可作为 HTTP API、MCP server 或 A2A agent 提供服务
- 默认本地模型（llamafile/Ollama），支持完全离线与气隙部署
- 打包为容器、单二进制（内置模型）、可启动 ISO 或 K8s 清单

## 适用场景

- 在自有硬件上离线运行基于自有文档的 RAG 问答
- 搭建监听 Telegram/Slack 等消息的定时或事件触发机器人
- 为 Claude、Cursor 等 MCP 客户端提供工具
- 编排多 agent 协作流水线并以二进制/ISO 分发

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7:  kdeps is a declarative, git-native, YAML-based framework for deterministic AI agent workflows.
> L23: kdeps turns one `workflow.yaml` into a self-hosted AI agent. A schedule, a chat message, a file, a webhook or an AP
> L32: - **Speaks the protocols.** Serve a workflow as an HTTP API, an MCP server or an A2A agent.

## 星数曲线

```mermaid
xychart-beta
    title "kdeps/kdeps 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-27 38 → 2026-12-26 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d5e7c4ad7dee` · [字段定义](../../DATASET.md)*
