# Azure-Samples/serverless-chat-langchainjs

⭐ 868 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Azure-Samples/serverless-chat-langchainjs) · 组织维护

**开发者示例：用 LangChain.js 在 Azure 上搭建 RAG 聊天应用**

Azure 官方示例模板，演示如何构建无服务器 RAG 聊天应用：前端为 Lit 聊天组件托管于 Azure Static Web Apps，API 用 Azure Functions + LangChain.js 做文档摄取与回答生成，向量库为 Azure Cosmos DB for NoSQL，文档存于 Blob Storage。支持 azd up 一键部署到 Azure（Azure OpenAI 模型），也支持用 Ollama 在本地完全离线运行而不需 Azure 账号；附 CodeTour 代码导读、聊天历史、引用核验指引与 CI/CD 配置说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangChain.js + Azure Cosmos DB NoSQL 向量库的 RAG 管线
- azd up 一键部署，含 GitHub Actions CI/CD 配置流程
- Ollama 本地运行路径（llama3.1 + nomic-embed-text），无需 Azure 账号
- CodeTour 无需启动应用即可浏览架构与文档摄取流程

## 适用场景

- 作为起点搭建企业文档问答聊天应用
- 无 Azure 账号时用 Ollama 本地体验 RAG 全流程
- 学习 LangChain.js 文档摄取、向量化与流式回答的实现
- 在 Azure 上部署并按指南加固企业级安全配置

## 场景标签

`聊天机器人` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L21: This sample shows how to build a serverless AI chat experience with Retrieval-Augmented Generation using LangChain.
> L48: - **Serverless Architecture**: Utilizes Azure Functions and Azure Static Web Apps for a fully serverless deployment
> L58: The quickest way is to use GitHub Codespaces that provides a preconfigured environment for you. Alternatively, you 

## 星数曲线

```mermaid
xychart-beta
    title "Azure-Samples/serverless-chat-langchainjs 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 867 --> 872
    line [869, 870, 871, 870, 868, 868]
```

2026-12-02 869 → 2027-01-01 868（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4b6e55daeaac` · [字段定义](../../DATASET.md)*
