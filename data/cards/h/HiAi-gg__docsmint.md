# HiAi-gg/docsmint

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/HiAi-gg/docsmint) · [官网](https://docsmint.com) · 个人维护

**自托管知识库，供 AI agent 通过 MCP 读写文档**

DocsMint 是可自托管的知识库/wiki：富文本编辑器与 Markdown 双视图、关键词+语义混合检索（含重排序与容错匹配）、GraphRAG 文档图、版本历史、导入导出（Markdown/DOCX/PDF）、带密码与有效期的分享。通过内置 MCP server、REST、TypeScript SDK 和 CLI 暴露 24 个工具，让 Claude、ChatGPT、Gemini 及自有代码读写同一文档库；提供 agent skills 和官方插件。Docker 一键部署，支持 OpenRouter 或本地 Ollama 作为 AI provider，无需 provider 时基础功能仍可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP server、REST、SDK、CLI，24 个工具供 AI agent 检索读写文档
- 混合检索：关键词+语义+容错匹配，重排序可提升 MRR/nDCG
- 数据留在自有的 PostgreSQL（pgvector、Apache AGE）与 S3 兼容存储；Ollama 时模型本地运行
- 支持 Docker 自托管与托管 Cloud 两种方式，移动端经浏览器安装使用

## 适用场景

- 为个人或团队的 AI agent 搭建可读写的知识库/agent memory
- 搭建支持语义搜索与文档图谱的自托管 wiki
- 让 Claude Code/ChatGPT 等客户端跨会话记住决策与结果

## 场景标签

`知识库管理` `Agent 记忆` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The self-hosted knowledge base your AI agents can read and edit.
> L82: Every client gets the same 24 tools to search, read, write, and organize documents,
> L165: - **Your infrastructure.** Documents, search index, and files stay in your own

## 星数曲线

```mermaid
xychart-beta
    title "HiAi-gg/docsmint 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-20", "2026-12-23", "2027-01-01"]
    y-axis "stars" 71 --> 74
    line [72, 73, 72, 73, 73]
```

2026-12-02 72 → 2027-01-01 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5b708a95fd88` · [字段定义](../../DATASET.md)*
