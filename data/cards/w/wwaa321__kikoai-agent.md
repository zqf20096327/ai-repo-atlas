# wwaa321/kikoai-agent

⭐ 12 · Vue · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/wwaa321/kikoai-agent) · [官网](http://www.moaono.com/) · 个人维护 · 中文 README

**本地运行的个人知识管理与长期协作 AI Agent 桌面应用**

基于 Electron 的本地 AI Agent 平台，笔记以 Markdown 文件存储，对话与记忆存于本地 SQLite。核心机制包括五层记忆架构与仿生遗忘、人格/反思/心智/认知维度配置、场景化工具箱（笔记、知识库检索、待办、浏览器、MCP 等）、写前快照与执行过程可见等安全设计。模型通过 OpenAI 兼容接口接入，支持 Ollama 离线运行。提供 Windows/macOS 安装包，也可从源码运行；限制包括 MCP 仅支持 Tools、知识库单文件索引上限 5MB、记忆不跨设备同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五层记忆架构（核心/活跃/归档/反思/关系图谱）与仿生遗忘策略
- 知识库基于 FTS5 全文检索与 jieba 中文分词，兼容 Obsidian Vault
- MCP 连接器支持 HTTP/SSE/stdio 三种传输，两级工具开关
- 配合 Ollama 本地模型可断网使用核心功能

## 适用场景

- 用 AI 管理和检索本地 Markdown 笔记并生成摘要
- 让 Agent 长期记住我的偏好与项目，跨会话持续协作
- 通过 MCP 把 Notion 等外部工具接入对话
- 断网环境下用本地模型处理个人知识库

## 场景标签

`知识库管理` `AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L23: KikoAI 是一款以**个人知识管理与长期协作**为核心定位的本地 AI Agent 平台。笔记以标准 Markdown 文件保存在你的文件夹里，对话、记忆、任务与应用数据存放在本地 SQLite 数据库中。
> L114: - **模型接入**：通过 `openai` SDK 兼容 OpenAI 接口，支持 DeepSeek、通义千问、智谱 AI、OpenAI 以及 Ollama 本地模型

## 星数曲线

```mermaid
xychart-beta
    title "wwaa321/kikoai-agent 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 5 --> 13
    line [6, 7, 8, 12, 12]
```

2026-12-19 6 → 2027-01-02 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3a9ce14d851f` · [字段定义](../../DATASET.md)*
