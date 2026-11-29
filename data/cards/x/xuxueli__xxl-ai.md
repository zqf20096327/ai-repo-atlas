# xuxueli/xxl-ai

⭐ 81 · TypeScript · GPL-3.0 · 推送 2026-11-22 · [GitHub](https://github.com/xuxueli/xxl-ai) · [官网](http://www.xuxueli.com/xxl-ai/) · 个人维护 · 中文 README

**云本结合的 AI Agent 开发平台：编排、发布与管理 Agent**

XXL-AI 是一个 AI Agent 开发平台，提供两种交付形态：云版为 Web 服务端，以 Agent 编排为核心，组合模型、系统指令、知识库、MCP 与 SKILL 构建并一键发布 Agent，配套多业务空间隔离、RBAC 权限、SSE 流式对话与集群部署；本地版为 mac/win/linux 桌面客户端，围绕本机项目目录提供对话、文件读写、终端、Git 与浏览器工具面板，多 Agent 编排，数据仅落本地 SQLite。云版依赖 MySQL + Redis + Milvus，随带 Docker Compose 部署栈。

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

- 云版 Agent 编排：模型+指令+知识库+MCP+SKILL 组合，发布生成 UUID 公开访问地址
- RAG 知识库文档分片向量化入库 Milvus，对话检索自动注入上下文
- 统一接入 OpenAI 兼容协议的多模型供应商管理
- 本地版零服务依赖、离线可用，数据仅落本地 SQLite，三档权限审批

## 适用场景

- 为团队快速构建并一键发布带知识库与工具的 Agent
- 按业务空间隔离数据、用 RBAC 治理 Agent 权限
- 在个人桌面端让 Agent 直接操作本机项目与终端
- 断网环境下使用本地工作台进行多 Agent 对话

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3:  XXL-AI, an AI Agent development platform.
> L27: XXL-AI 是一个「**云本结合**」的 AI Agent 开发平台，提供两种同源同品牌、能力互补的交付形态，可按团队规模与使用场景独立选用，也可组合使用：
> L29: > - **云版**：以 Agent 编排为中枢，标准化扩展「MCP + SKILL + RAG」，配套多供应商、空间隔离、RBAC 权限与流式对话等工程化底座，可快速构建并一键发布 Agent。开源、开箱即用，支持集群部署与生产

## 星数曲线

```mermaid
xychart-beta
    title "xuxueli/xxl-ai 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 48 --> 84
    line [51, 57, 63, 64, 65, 69, 71, 72, 74, 77, 81, 81]
```

2026-10-27 51 → 2026-11-29 81（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e0b701d4ff22` · [字段定义](../../DATASET.md)*
