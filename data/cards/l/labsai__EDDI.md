# labsai/EDDI

⭐ 393 · Java · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/labsai/EDDI) · [官网](https://eddi.technology) · 组织维护

**自托管 AI agent 管理服务器：限制行为、人工审批、全程审计**

EDDI 是部署在自有基础设施上的 AI agent 管理服务器：agent 以版本化 JSON 配置定义模型、提示词、工具、知识与审批点，通过一个 Docker 镜像提供 REST API、管理面板与聊天 UI。核心机制包括 19 个模型提供方接入、RAG（8 种嵌入、6 种向量库）、持久记忆、多 agent 群组讨论、审批门（Manager/Slack/MCP）、HMAC 签名的追加式审计账本与 GDPR/CCPA 删除导出。提供安装脚本、Docker Compose、Kubernetes/OpenShift 部署路径；生产环境需配置认证（Keycloak）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 即配置：模型/提示词/工具/知识为版本化 JSON，可 diff 与导出 ZIP
- 审批门覆盖整轮、单次工具调用与群组讨论阶段
- 追加式审计账本，配置签名密钥后 HMAC 签名
- MCP server（121 工具）与 MCP client，支持 A2A 与 OpenAI 兼容 API

## 适用场景

- 在自有服务器上运行受治理约束的 agent 团队
- 关键操作需人工审批的企业 agent 流程
- 需要每步留痕与成本记录的合规部署
- 让 Claude/Cursor 等 MCP 助手代为创建和管理 agent

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent management system.** Run teams of AI agents on your own infrastructure, limit what they 
> L29: - **Open protocols.** EDDI is an MCP server (121 tools) and an MCP client, speaks A2A, and can serve deployed agent
> L31: EDDI is a service you deploy, not a library you import. If you want agent logic inside your own Java application, a

## 星数曲线

```mermaid
xychart-beta
    title "labsai/EDDI 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-19", "2026-12-05"]
    y-axis "stars" 386 --> 395
    line [388, 387, 389, 391, 392, 393, 394, 393, 393]
```

2026-11-02 388 → 2026-12-05 393（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `45f12c7272ff` · [字段定义](../../DATASET.md)*
