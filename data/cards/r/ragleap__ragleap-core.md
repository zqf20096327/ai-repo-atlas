# ragleap/ragleap-core

⭐ 33 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ragleap/ragleap-core) · [官网](https://ragleap.com) · 个人维护

**自托管 AI 员工平台：先经审批再执行业务动作**

RagLeap Core 是一个自托管 AI 员工平台的引擎，提供 50 个角色化 AI 员工（9 个通用职能加 37 个垂直角色），从自有文档回答问题，发邮件、Slack/webhook 消息、更新 CRM、建日历事件等动作默认经审批门控。支持 off/semi/full 三档自治模式、网络隔离沙箱工具、Graph RAG 检索、结果加权记忆与定时检查。MIT 许可、无许可密钥、声明无托管 SaaS 计划；通过 Docker 一键脚本安装，Windows 安装器仅在两台机器上验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 50 个角色化 AI 员工，含三角色评审面板（Critic/Judge/Panel Chair）
- 所有动作默认经审批门控，工具在无网络沙箱中运行
- 可用 Ollama 完全本地运行（聊天与嵌入），或接入 21 个命名 provider 及任意 OpenAI 兼容端点
- 附带 RAG/Graph/工具/语音等多语言库（Python/Java/npm）及 Helm/K8s 部署组件

## 适用场景

- 让 AI 员工基于自有文档回答客户与内部问题
- 邮件、Slack、CRM 更新等业务动作需人工审批后才执行
- 无外网环境用 Ollama 本地搭建问答助手

## 场景标签

`工作流自动化` `RAG` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L63: RagLeap Core is the open-source engine behind RagLeap — a self-hosted AI employee platform: AI employees that ask b
> L65: **50 role-based AI Employees:** 9 core generalist roles (AI Manager, Secretary, CEO, Sales, Support, HR, Finance, M
> L75: - Can run fully local with Ollama for chat and embeddings (small models on a CPU are slower and less accurate than 

## 星数曲线

```mermaid
xychart-beta
    title "ragleap/ragleap-core 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-27"]
    y-axis "stars" 25 --> 34
    line [26, 27, 28, 32, 31, 32, 33, 33]
```

2026-11-28 26 → 2026-12-27 33（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0944f61a2e17` · [字段定义](../../DATASET.md)*
