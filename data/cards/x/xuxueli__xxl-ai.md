# xuxueli/xxl-ai

⭐ 104 · TypeScript · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/xuxueli/xxl-ai) · [官网](http://www.xuxueli.com/xxl-ai/) · 个人维护 · 中文 README

**云本结合的 AI Agent 开发平台：编排、RAG、MCP 一体**

XXL-AI 是以 Agent 编排为核心的开发平台，交付云版（Web 服务端，面向团队）与本地版（桌面客户端，面向个人）两种形态。云版将模型、系统指令、知识库、MCP 与 SKILL 组合为 Agent，提供一键发布、SSE 流式对话、RBAC 权限与空间隔离；本地版围绕本机项目目录提供对话、文件读写、终端与 Git 工具面板，数据仅落本地 SQLite，离线可用。GPL v3 开源，云版依赖 MySQL + Redis（Milvus 可选）。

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

- Agent 编排：模型 + 指令 + 知识库 + MCP + SKILL 组合绑定，一键发布生成公开访问地址
- RAG 知识库：文档分片向量化入库，对话时检索注入；支持远程与本地 MCP 服务接入
- 多供应商接入：统一 OpenAI 兼容协议，支持连通性测试与远程模型导入
- 本地版零依赖：三平台一键安装，数据仅落 SQLite，断网可用，三档权限审批

## 适用场景

- 团队构建并发布带知识库与工具能力的 Agent
- 个人在本机项目目录内通过 Agent 进行文件、终端与 Git 操作
- 企业内按空间隔离与 RBAC 权限管理多个业务 Agent

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3:  XXL-AI, an AI Agent development platform.
> L25: XXL-AI is an AI Agent development platform delivered in two forms — **Cloud** (web / server) and **Desk** (desktop 
> L29: > - **云版**：以 Agent 编排为中枢，标准化扩展「MCP + SKILL + RAG」，配套多供应商、空间隔离、RBAC 权限与流式对话等工程化底座，可快速构建并一键发布 Agent。开源、开箱即用，支持集群部署与生产

## 星数曲线

```mermaid
xychart-beta
    title "xuxueli/xxl-ai 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 79 --> 106
    line [81, 84, 85, 86, 88, 89, 92, 98, 97, 98, 101, 103, 104, 104]
```

2026-11-27 81 → 2026-12-26 104（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `524ab7b07df2` · [字段定义](../../DATASET.md)*
