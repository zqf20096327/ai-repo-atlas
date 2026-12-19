# ragleap/ragleap-core

⭐ 32 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ragleap/ragleap-core) · [官网](https://ragleap.com) · 个人维护

**自托管 AI 员工平台：文档问答+审批门控工具执行**

RagLeap Core 是 RagLeap 平台的开源核心引擎，提供自托管的 AI 员工：从自有服务器上的文档回答问题，并在用户审批后才执行发邮件、写 CRM、建日历等动作。包含 50 个角色型员工、off/semi/full 三档自治模式、无网络沙箱工具、MCP 客户端 allowlist、Graph RAG（Neo4j）与 token 预算。以 PyPI/Maven/npm 多语言包发布，提供一键安装脚本与 /office 仪表盘，可用 Ollama 全本地运行。Windows 安装器仅经两台机器验证，macOS/Linux 桌面端未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 50 个角色型 AI 员工（9 核心+37 垂直角色+评审小组）
- 审批门控的三档自治模式，敏感角色不可完全自治
- Graph RAG（Neo4j）与可插拔向量后端（Chroma/LanceDB/Redis 等）
- Python/Java/npm 多语言包与 Helm/K8s/Terraform/Ansible 部署库

## 适用场景

- 自托管基于自有文档的企业问答助手
- 需要人工审批后才执行邮件/CRM/日历等动作的自动化
- 用 Ollama 在本地无 API key 环境运行 AI 员工
- 用 Helm/K8s 部署整套 RAG 与 agent 栈

## 场景标签

`工作流自动化` `文档问答` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L63: RagLeap Core is the open-source engine behind RagLeap — a self-hosted AI employee platform: AI employees that ask b
> L11: **RAG and retrieval (Python, Java, npm)**
> L73: - Safe tools, all opt-in: Python and shell in a network-less sandbox, read-only page fetch, an MCP client with an a

## 星数曲线

```mermaid
xychart-beta
    title "ragleap/ragleap-core 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 23 --> 33
    line [24, 25, 26, 27, 28, 32, 31, 31]
```

2026-11-20 24 → 2026-12-19 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5f1661238b43` · [字段定义](../../DATASET.md)*
