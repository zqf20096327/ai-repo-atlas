# kdeps/kdeps

⭐ 40 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/kdeps/kdeps) · [官网](https://kdeps.com) · 组织维护

**YAML 声明式 AI 代理工作流框架，自托管本地模型运行**

kdeps 是一个基于 YAML 的声明式、git-native AI 代理工作流框架：把一个 workflow.yaml 变成自托管的 AI 代理，由调度器、聊天消息、文件、webhook 或 API 调用触发运行，流程按 requires 顺序执行确定性步骤，带轮次上限的代理循环调用工具，默认通过 llamafile 和 Ollama 使用本地模型，数据不出本地网络甚至可气隙运行。工作流可作为容器镜像、单二进制、可启动 ISO 或 Kubernetes 清单部署，并以 HTTP API、MCP 服务器或 A2A 代理形式对外提供服务。安装提供 brew、脚本及 PowerShell 途径，采用 Apache 2.0 许可。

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

- YAML 声明式工作流：确定性步骤 + 带轮次上限的代理循环
- 默认本地模型（llamafile/Ollama），支持完全离线气隙运行
- 以容器、二进制（含模型）、ISO 或 Kubernetes 清单部署
- 可服务为 HTTP API、MCP 服务器或 A2A 代理，提供加密 vault 存放密钥

## 适用场景

- 在本地网络内用 RAG 回答自有文档问题
- 为 Telegram/Slack/Discord/WhatsApp 搭建事件驱动聊天机器人
- 为 Claude 或 Cursor 等 MCP 客户端提供工具
- 把代理打包成 USB 随身设备或离线定时任务

## 场景标签

`工作流自动化` `聊天机器人` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L7:  kdeps is a declarative, git-native, YAML-based framework for deterministic AI agent workflows.
> L76: 1. **Workflows** - a YAML pipeline. Each event starts one run: an API call, an MCP tool call, an A2A message, a fil
> L28: - **Your hardware, your data.** Local models through llamafile and Ollama. Nothing leaves your network unless a ste

## 星数曲线

```mermaid
xychart-beta
    title "kdeps/kdeps 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-30", "2027-01-01"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-12-03 38 → 2027-01-01 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `579c366b3b78` · [字段定义](../../DATASET.md)*
