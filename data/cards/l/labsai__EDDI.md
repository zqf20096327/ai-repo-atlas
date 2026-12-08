# labsai/EDDI

⭐ 394 · Java · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/labsai/EDDI) · [官网](https://eddi.technology) · 组织维护

**自托管 AI agent 管理服务器：运行、限制、审批并审计每一步**

以 Java/Quarkus 实现的自托管 agent 管理服务器，介于用户、LLM 与业务系统之间。Agent 以版本化 JSON 配置定义模型、提示词、工具、知识与审批门槛。支持 19 家模型提供商与本地模型、多 agent 群组讨论、持久记忆、RAG（8 种嵌入、6 种向量库）。安全机制包括工具白名单、无 eval/脚本引擎、信封加密密钥库、逐级审批门与 HMAC 签名的追加式审计账本，内置 GDPR/CCPA 删除导出。一个 Docker 镜像提供 REST API、管理台与聊天 UI。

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

- Agent 即配置：版本化 JSON 文档，可 diff、导出 ZIP、跨实例同步
- 审批门：整轮、单次工具调用或群组讨论阶段可等待人工批准
- 追加式审计账本（HMAC 签名）与 GDPR/CCPA 删除导出
- MCP server（123 工具）与 MCP client、A2A、OpenAI 兼容 /v1 API

## 适用场景

- 在企业自有服务器上运行需要人工审批环节的 agent
- 为 agent 操作建立完整可审计记录以满足合规要求
- 用 Claude/Cursor 等 MCP 客户端远程创建和管理 agent
- 组建多 agent 群组进行带投票与共享产物的协作讨论

## 场景标签

`多智能体` `聊天机器人` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent management system.** Run teams of AI agents on your own infrastructure, limit what they 
> L31: EDDI is a service you deploy, not a library you import. If you want agent logic inside your own Java application, a
> L129: |🧠 **LLMs**|19 providers, among them OpenAI, Anthropic, Gemini, Mistral, Azure OpenAI, Bedrock, Vertex AI and Olla

## 星数曲线

```mermaid
xychart-beta
    title "labsai/EDDI 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-19", "2026-12-07", "2026-12-08"]
    y-axis "stars" 388 --> 395
    line [389, 391, 392, 393, 394, 393, 394, 394]
```

2026-11-08 389 → 2026-12-08 394（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9765d3736a44` · [字段定义](../../DATASET.md)*
