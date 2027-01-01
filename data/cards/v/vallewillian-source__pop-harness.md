# vallewillian-source/pop-harness

⭐ 3 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/vallewillian-source/pop-harness) · [官网](https://popharness.popatende.com.br) · 个人维护

**自托管客服 AI 引擎：WhatsApp 接入、知识库检索与人工接管**

单进程 Rust 服务 + SQLite 存储，运行多个公司的客服 agent：接收客户消息、在知识库与产品目录中检索、由语言模型生成回复并经原渠道送达，全程记录每步以便事后解释。每个 org 隔离各自的知识库、文件与 token；对话可转人工，团队在 Console 收件箱回复。嵌入向量本地运行（MiniLM/ONNX）；模型客户端仅支持 OpenAI 兼容 API，原生渠道为 EvolutionAPI 的 WhatsApp；处于 0.x 阶段，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多租户（org）隔离：每公司独立的 agent、知识库、目录与 token
- 每轮记录检索、工具调用与决策，Console 提供 "Why →" 解释面板
- 人工接管：转人工后由团队在 Console 或 Matrix 镜像回复
- 管理 API 暴露为 MCP 端点（POST /mcp），AI 客户端可操作组织

## 适用场景

- 用自有数据和模型 key 自托管 AI 客服
- 代理商/SaaS 为多家公司提供隔离的客服 agent
- AI 回复不了时无缝转人工继续对话

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: **An open-source AI customer-service engine that runs many companies' agents on one self-hosted server.**
> L35: POP Harness receives a customer's message, decides what to do, looks things up in the company's knowledge
> L39: It is designed for people who need to **run many companies' support agents on the same server**, keeping each

## 星数曲线

```mermaid
xychart-beta
    title "vallewillian-source/pop-harness 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `44e5ebd88572` · [字段定义](../../DATASET.md)*
