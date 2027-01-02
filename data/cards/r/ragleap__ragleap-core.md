# ragleap/ragleap-core

⭐ 34 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ragleap/ragleap-core) · [官网](https://ragleap.com) · 个人维护

**自托管 AI 员工平台：基于自有文档回答并经审批执行动作**

RagLeap Core 是 RagLeap 平台的开源引擎（MIT，无许可证密钥，声明无计划托管云 SaaS），面向需要私有化部署的企业/团队。提供 50 个角色化 AI 员工（9 个通才角色 + 37 个垂直角色 + 研究员 + 三角色评审面板），从自有文档回答，经审批门执行邮件、Slack、webhook、HubSpot、日历与沙箱工具等动作；支持 off/semi/full 三档自治模式、结果加权自学习记忆、定时检查、/office 仪表盘与审计日志。可经 Ollama 完全本地运行，或接 22 个具名提供商。RAG/图谱/向量库等组件以 Python、Java、npm 多包分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50 个角色化 AI 员工，默认审批门（approval-gated），敏感角色不可完全自治
- 可经 Ollama 完全本地运行，或接 22 个具名提供商与任意 OpenAI 兼容端点
- Graph RAG（Neo4j）与 6 种内置向量后端，Python/Java/npm 多语言包
- 无网络沙箱工具、MCP 客户端 allowlist、token 预算与操作审计日志

## 适用场景

- 在自己的服务器上基于内部文档搭建带审批的 AI 员工
- 让 AI 员工在人工批准后发邮件、写 CRM、建日历事件
- 无 API key 的完全本地化部署（Ollama）
- 用 Helm/Terraform/Ansible 库部署到 Kubernetes

## 场景标签

`工作流自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L63: RagLeap Core is the open-source engine behind RagLeap — a self-hosted AI employee platform: AI employees that ask b
> L75: - Can run fully local with Ollama for chat and embeddings (small models on a CPU are slower and less accurate than 

## 星数曲线

```mermaid
xychart-beta
    title "ragleap/ragleap-core 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 26 --> 35
    line [27, 28, 32, 31, 32, 33, 34, 34]
```

2026-12-03 27 → 2027-01-02 34（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `b296db72429d` · [字段定义](../../DATASET.md)*
