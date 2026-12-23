# ragleap/ragleap-core

⭐ 33 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ragleap/ragleap-core) · [官网](https://ragleap.com) · 个人维护

**自托管 AI 员工平台核心引擎：动作前需审批的企业代理系统**

RagLeap Core 是自托管 AI 员工平台的开源引擎，MIT 许可、无许可键、不依赖厂商云。提供 50 个角色化 AI 员工（9 个通用角色+37 个垂直角色+研究角色+三人评审小组），默认审批门控，支持 off/semi/full 三种自治模式；文档问答基于自有服务器，审批后可执行发邮件、更新 CRM、建日历事件、沙箱运行工具等动作。提供 RAG/Graph RAG、记忆、语音、追踪等 Python/Java/npm 库，支持 Ollama 全本地运行或 20 家命名供应商及任意 OpenAI 兼容端点。一条 curl 脚本安装，需 Docker。维护者声明 Windows 安装器仅在两台机器上验证过，macOS/Linux 桌面未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50 个角色化 AI 员工，默认审批门控，三档自治模式
- 文档问答+审批后动作：邮件/Slack/HubSpot/日历/沙箱工具/MCP 客户端
- 多语言库矩阵：RAG、Graph RAG、向量后端、记忆、语音、追踪、K8s 运维（Python/Java/npm）
- 可用 Ollama 实现全本地无 API key 运行

## 适用场景

- 在企业内网自托管基于自有文档问答的 AI 员工
- 需要人工审批每个动作的业务自动化（邮件、CRM、日程）
- 用 Graph RAG 与知识图谱做文档检索
- 本地无 API key 环境下用 Ollama 运行完整栈

## 场景标签

`工作流自动化` `文档问答` `RAG` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L63: RagLeap Core is the open-source engine behind RagLeap — a self-hosted AI employee platform: AI employees that ask b
> L75: - Can run fully local with Ollama for chat and embeddings (small models on a CPU are slower and less accurate than 
> L105: pip install ragleap-rag

## 星数曲线

```mermaid
xychart-beta
    title "ragleap/ragleap-core 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 23 --> 34
    line [24, 25, 26, 27, 28, 32, 31, 32, 33, 33]
```

2026-11-24 24 → 2026-12-23 33（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a4d7d663a6d1` · [字段定义](../../DATASET.md)*
