# xuxueli/xxl-ai

⭐ 108 · TypeScript · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/xuxueli/xxl-ai) · [官网](http://www.xuxueli.com/xxl-ai/) · 个人维护 · 中文 README

**云本结合的 AI Agent 开发平台：编排、RAG、MCP、一键发布**

XXL-AI 是一个 AI Agent 开发平台，提供两种交付形态：云版为 B/S Web 应用，面向团队，提供 Agent 编排、RAG 知识库、MCP 工具接入、SKILL 技能、多供应商模型接入、空间隔离与 RBAC 权限，支持集群部署与一键发布；本地版为跨平台桌面客户端，面向个人，围绕本机项目目录提供对话、文件读写、终端命令、Git 审核等能力，数据存于本地 SQLite，离线可用。云版依赖 MySQL、Redis 与可选 Milvus，随带 Docker Compose 部署栈；本地版提供 mac/Windows/Linux 安装包，零依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 编排：模型 + 指令 + 知识库 + MCP + SKILL 组合，发布后生成公开访问地址
- RAG 知识库：文档分片向量化入库，对话时检索上下文自动注入
- 统一接入 OpenAI 兼容协议（Deepseek、智谱GLM、Ollama 等 70+ 厂商）
- 本地版仅用 SQLite 存储，断网可用，提供三档权限模式与危险命令拦截

## 适用场景

- 团队搭建可一键发布、带权限治理的 Agent 应用
- 接入多个模型供应商并统一管理模型与连通性
- 个人在本地对项目目录进行对话、文件读写与 Git 审核
- 通过 Cron 定时触发 Agent 自主执行任务

## 场景标签

`Agent 框架` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L25: XXL-AI is an AI Agent development platform delivered in two forms — **Cloud** (web / server) and **Desk** (desktop 
> L29: > - **云版**：以 Agent 编排为中枢，标准化扩展「MCP + SKILL + RAG」，配套多供应商、空间隔离、RBAC 权限与流式对话等工程化底座，可快速构建并一键发布 Agent。开源、开箱即用，支持集群部署与生产
> L30: > - **本地版**：跨平台桌面客户端：面向个人的本地工作台，围绕本机项目目录提供对话、文件读写、终端命令、Git 审核与文件 / 浏览器工具面板等能力；支持多 Agent 编排、项目记忆，安装即用、离线可用，数据仅落本地 SQ

## 星数曲线

```mermaid
xychart-beta
    title "xuxueli/xxl-ai 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 83 --> 110
    line [85, 86, 88, 89, 92, 98, 97, 98, 101, 103, 104, 107, 108, 108]
```

2026-12-04 85 → 2027-01-02 108（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1ab710ef2a77` · [字段定义](../../DATASET.md)*
