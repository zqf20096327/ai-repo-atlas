# kdeps/kdeps

⭐ 38 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/kdeps/kdeps) · [官网](https://kdeps.com) · 组织维护

**给开发者的 YAML 声明式 AI agent 工作流编排框架**

kdeps 将单个 workflow.yaml 编译为自托管的 AI agent：定时任务、聊天消息、文件、webhook 或 API 调用触发一次运行，流程按 requires 顺序执行确定性步骤，含循环工具调用的 agent 作为其中一个步骤，完成后由连接器发送结果。默认使用本地模型（llamafile、Ollama），支持完全离线与气隙环境。同一份 YAML 可打包为容器镜像、单二进制、可启动 ISO 或 Kubernetes 清单部署；工作流可作为 HTTP API、MCP 服务器或 A2A agent 对外提供服务。Apache 2.0 许可。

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

- 一个 workflow.yaml 生成自托管 agent，支持 API/MCP/A2A 三种服务形式
- 本地模型运行（llamafile、Ollama），支持气隙离线部署
- 打包为容器、含模型的单二进制、可启动 ISO 或 K8s 清单
- 逻辑即 git 中的 YAML，kdeps test 运行 evals

## 适用场景

- 把内部文档问答（RAG）以离线方式部署在自己服务器上
- 为 Telegram/Slack/Discord/WhatsApp 搭建事件驱动的聊天机器人
- 为 Claude、Cursor 等 MCP 客户端提供工具
- 搭建多个 agent 相互移交任务的协作流程

## 场景标签

`Agent 框架` `RAG` `聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  kdeps is a declarative, git-native, YAML-based framework for deterministic AI agent workflows.
> L23: kdeps turns one `workflow.yaml` into a self-hosted AI agent. A schedule, a chat message, a file, a webhook or an AP
> L32: - **Speaks the protocols.** Serve a workflow as an HTTP API, an MCP server or an A2A agent.

## 星数曲线

```mermaid
xychart-beta
    title "kdeps/kdeps 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-07 37 → 2026-12-07 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `85b982529707` · [字段定义](../../DATASET.md)*
