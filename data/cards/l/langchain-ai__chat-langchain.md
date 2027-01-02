# langchain-ai/chat-langchain

⭐ 6,487 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/langchain-ai/chat-langchain) · [官网](https://chat.langchain.com) · 组织维护

**面向 LangChain 文档的问答助手 agent 示例项目**

一个文档问答助手，回答关于 LangChain、LangGraph、LangSmith 的问题，同时演示如何用 LangChain Agents、Managed Deep Agents 与 Guardrails 构建生产可部署的 agent。工作流依次执行：话题守卫校验、经托管 MCP 连接器检索官方文档、查询 Pylon 知识库获取已知问题、生成回答、自动校验回答中的 URL。仓库含 Next.js 前端，用户经 Supabase 认证，部署到 Managed Deep Agents 运行时。运行需配置 ANTHROPIC_API_KEY 与 Pylon 相关密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档检索经托管 MCP 连接器读取 LangChain 官方文档
- Pylon 知识库检索已知问题与解决方案
- 回答中的 URL 在输出前自动校验
- Guardrails 过滤与主题无关的查询

## 适用场景

- 查询 LangChain/LangGraph/LangSmith 官方文档相关问题
- 参考该项目构建自己的文档问答 agent
- 部署带身份认证与线程管理的托管 agent 服务

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L11: This is a documentation assistant agent that helps answer questions about LangChain, LangGraph, and LangSmith. It d
> L101: 4. **Response Generation** - Synthesizes a helpful answer

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/chat-langchain 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 6478 --> 6488
    line [6479, 6480, 6479, 6480, 6482, 6484, 6483, 6484, 6485, 6486, 6485, 6486, 6487, 6487]
```

2026-12-03 6,479 → 2027-01-02 6,487（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `71a3881e5c06` · [字段定义](../../DATASET.md)*
