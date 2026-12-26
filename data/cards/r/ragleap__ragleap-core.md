# ragleap/ragleap-core

⭐ 33 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ragleap/ragleap-core) · [官网](https://ragleap.com) · 个人维护

**自托管 AI 员工平台引擎：文档问答+审批门控动作执行**

RagLeap Core 是自托管 AI 员工平台 RagLeap 的开源核心引擎（MIT），提供 50 个角色化 AI 员工（9 个通用角色+37 个垂直角色+评审面板），从自有文档回答并可执行发邮件、Slack/webhook、更新 HubSpot、建日历事件、运行沙箱工具等操作，所有动作默认经审批门控；支持 Ollama 全本地运行或 21 个具名 provider 及任意 OpenAI 兼容端点；附带 RAG/graph/vectorstores/voice/agents/ops 等多语言包和 Kubernetes 部署组件。Windows 安装器仅在两台机器上验证过，macOS/Linux 桌面未验证。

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

- 50 个角色化 AI 员工，三档自治模式（off/semi/full），动作默认过审批门控
- 可用 Ollama 全本地运行（聊天+嵌入），或 21 个具名 provider/OpenAI 兼容端点
- Python/Java/npm 多语言包：RAG、Neo4j 图索引、多后端向量库、MCP 客户端
- 可选无网络沙箱执行 Python/shell，失败登录限流与动作审计日志

## 适用场景

- 在自己服务器上基于内部文档搭建问答型 AI 员工
- 需要人工审批后才执行邮件/CRM/日历等外部动作
- 无 API key 的全本地化部署（Ollama + CPU）
- 用 Helm/Terraform/Ansible 组件部署到 Kubernetes 或自有服务器

## 场景标签

`工作流自动化` `文档问答` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L63: RagLeap Core is the open-source engine behind RagLeap — a self-hosted AI employee platform: AI employees that ask b
> L75: - Can run fully local with Ollama for chat and embeddings (small models on a CPU are slower and less accurate than 
> L193: Need a small agent loop for your own model? `ragleap-agents` runs one proposed action at a time (or, optionally si

## 星数曲线

```mermaid
xychart-beta
    title "ragleap/ragleap-core 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 25 --> 34
    line [26, 27, 28, 32, 31, 32, 33, 33]
```

2026-11-27 26 → 2026-12-26 33（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `58b6255b5088` · [字段定义](../../DATASET.md)*
