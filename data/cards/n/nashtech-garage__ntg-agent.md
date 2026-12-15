# nashtech-garage/ntg-agent

⭐ 106 · C# · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/nashtech-garage/ntg-agent) · 组织维护

**基于 Microsoft Agent Framework 的 C# 聊天机器人示例项目**

一个用于探索和构建聊天机器人应用的 C# 项目，采用 .NET Aspire 编排本地服务，包含编排后端、MCP server、Blazor 聊天界面、管理后台和 CopilotKit AG-UI React 客户端。RAG 与文档检索通过 LightRAG 容器实现，每个 agent 各建一个容器；知识提供方经 IKnowledgeService 抽象可配置替换。安装脚本可自动配置环境并提示输入 LLM 凭据；默认管理员账号 admin@ntgagent.com，README 提示在共享环境使用前须修改默认密码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 .NET Aspire 编排 SQL Server、迁移作业、后端服务与多个 Web 客户端
- LightRAG 按 agent 维度建容器，知识提供方经抽象接口可配置替换
- 支持多 LLM/嵌入绑定：openai、ollama、lollms、azure_openai、bedrock、gemini
- 提供 curl 一键安装脚本与 ./ntg Bash 开发命令助手

## 适用场景

- 本地搭建带管理后台的聊天机器人示例并接入自己的 LLM 凭据
- 以 LightRAG 容器为 agent 配置文档上传与 RAG 检索
- 切换 LLM/embedding 提供方而无需改动应用流程

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: NTG Agent is a C# project for exploring and building chatbot applications with modern AI and agent technologies.
> L20: - Microsoft Agent Framework
> L99: The installer lets you select the global LLM and embedding providers independently. The default provider for both i

## 星数曲线

```mermaid
xychart-beta
    title "nashtech-garage/ntg-agent 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-19", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-13", "2026-12-15"]
    y-axis "stars" 97 --> 107
    line [98, 99, 100, 101, 103, 104, 105, 106, 106]
```

2026-11-07 98 → 2026-12-15 106（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `298d8571eebe` · [字段定义](../../DATASET.md)*
