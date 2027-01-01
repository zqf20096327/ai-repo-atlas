# ragleap/ragleap-core

⭐ 34 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ragleap/ragleap-core) · [官网](https://ragleap.com) · 个人维护

**自托管 AI 员工平台：审批门控的企业智能体引擎**

RagLeap Core 是自托管 AI 员工平台的开源核心引擎（MIT），基于自有文档回答并执行需人工审批的动作：发送邮件/Slack/webhook、更新 HubSpot、创建日历事件、运行沙箱工具。提供 50 个角色化 AI 员工（9 个通才角色+37 个垂直角色+研究员工+三角色评审组）、三档自治模式（默认 off）、结果加权记忆、Graph RAG（Neo4j）、MCP 客户端与 /office 仪表盘。一键脚本安装依赖 Docker，支持 Ollama 全本地运行或 22 家命名供应商及 OpenAI 兼容端点。Windows 安装器仅经两台机器验证，macOS/Linux 桌面未验证。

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

- 50 个角色化 AI 员工：9 通才+37 垂直角色+AI Researcher+三角色评审组
- 三档自治模式，默认 off，敏感角色永不 fully autonomous
- 审批门控的 act-observe agent 循环与无网络沙箱工具、MCP 白名单客户端
- 多语言 SDK（Python/Java/npm）覆盖 RAG、graph、vectorstores、tools、ops 等模块

## 适用场景

- 企业自托管部署基于自有文档回答并需审批的 AI 员工
- 销售/HR/客服等部门的审批门控业务自动化
- 无 API key 的全本地 Ollama 部署处理内部文档
- 用 ragleap-ops/Helm chart 部署 Kubernetes 全栈并接入可观测性

## 场景标签

`工作流自动化` `RAG` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L63: RagLeap Core is the open-source engine behind RagLeap — a self-hosted AI employee platform: AI employees that ask b
> L75: - Can run fully local with Ollama for chat and embeddings (small models on a CPU are slower and less accurate than 
> L193: Need a small agent loop for your own model? `ragleap-agents` runs one proposed action at a time (or, optionally si

## 星数曲线

```mermaid
xychart-beta
    title "ragleap/ragleap-core 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 35
    line [26, 27, 28, 32, 31, 32, 33, 34, 34]
```

2026-12-02 26 → 2027-01-01 34（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d615f84a8b66` · [字段定义](../../DATASET.md)*
