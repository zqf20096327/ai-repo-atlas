# kdeps/kdeps

⭐ 39 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/kdeps/kdeps) · [官网](https://kdeps.com) · 组织维护

**用 YAML 声明式编排 AI agent 工作流的本地框架**

kdeps 将单个 workflow.yaml 转为自托管的 AI agent：调度器或监听器（Telegram、Slack、Discord、WhatsApp、webhook、文件等）触发一次运行，按 requires 顺序执行确定性步骤，带轮次上限的 agent 循环调用工具，由连接器发送结果。默认使用本地模型（llamafile/Ollama），数据不出内网，可完全离线运行。同一 YAML 可打包为容器镜像、单二进制文件、可引导 ISO 或 Kubernetes 清单部署，支持以 HTTP API、MCP server 或 A2A agent 形式对外服务。Apache 2.0 许可。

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

- YAML 声明式工作流，逻辑入 git，可用 pull request 审查变更
- 监听器（Telegram/Slack/Discord/WhatsApp/webhook/websocket/文件/Chrome 标签页）逐事件触发运行
- 本地模型运行（llamafile 与 Ollama），支持完全离线与 air-gapped 环境
- 同一 YAML 可打包为容器、单二进制（内含模型）、ISO 或 Kubernetes 清单

## 适用场景

- 在自有服务器上跑离线 RAG 问答机器人
- 搭建定时任务 nightly job 自动读取、排序并出报告
- 为 Claude、Cursor 等 MCP 客户端提供工具
- 构建多个 agent 相互交接工作的协作流程

## 场景标签

`Agent 框架` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  kdeps is a declarative, git-native, YAML-based framework for deterministic AI agent workflows.
> L23: kdeps turns one `workflow.yaml` into a self-hosted AI agent. A schedule, a chat message, a file, a webhook or an AP

## 星数曲线

```mermaid
xychart-beta
    title "kdeps/kdeps 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-16", "2026-12-23"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-24 38 → 2026-12-23 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `53fcf11312f7` · [字段定义](../../DATASET.md)*
