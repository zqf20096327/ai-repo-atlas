# rriyansh/RAG-Assistant

⭐ 4 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/rriyansh/RAG-Assistant) · [官网](https://iamreyansh.online/projects/resoagent) · 个人维护

**面向个人与团队的 PDF 问答工作区，带页码引用溯源**

由 Next.js 前端与 Python FastAPI 后端组成的 RAG 应用：将 PDF/URL 切块嵌入后写入 Chroma 索引，用户以自然语言提问，回答附页码引用并可打开原始页面核对。支持 Chat 与 Agent 两种模式，Agent 模式可接入远程 MCP 服务器执行工具（含 GitHub 变更审查），并提供企业版部署（工作区成员校验、团队文档共享）。嵌入默认用本地 Ollama nomic-embed-text，可切换 OpenAI；聊天模型支持托管 NVIDIA、Kilo Gateway 及自定义 OpenAI 兼容端点。提供移动端 Capacitor 构建与 Docker 部署。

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

- 回答附页码引用，可打开源页面核对检索证据
- 嵌入默认本地 Ollama（nomic-embed-text），可切换 OpenAI
- Agent 模式接入 MCP 服务器，工具执行前有显式同意步骤
- 连接器目录含 35 个条目、5 类服务，企业模式支持工作区成员校验

## 适用场景

- 对政策手册、文档等多份 PDF 提问并核对引用页
- 为团队搭建带成员校验的共享文档问答工作区
- 本地化文档嵌入，索引与检索用同一本地模型
- 在聊天工作区中通过 MCP 工具让 Agent 处理任务

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Reso Agent is a retrieval-augmented generation (RAG) workspace for asking questions about PDFs and opening the sourc
> L30: - **Ask questions across multiple PDFs with source citations.** Index policy manuals, documentation or reference ma
> L113: 2. Choose an embedding provider in `.env`. The default is Ollama with `nomic-embed-text`. With Ollama running loca

## 星数曲线

```mermaid
xychart-beta
    title "rriyansh/RAG-Assistant 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-17"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-13 4 → 2026-12-17 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4bc595321d46` · [字段定义](../../DATASET.md)*
