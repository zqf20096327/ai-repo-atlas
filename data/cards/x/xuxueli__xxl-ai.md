# xuxueli/xxl-ai

⭐ 84 · TypeScript · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/xuxueli/xxl-ai) · [官网](http://www.xuxueli.com/xxl-ai/) · 个人维护 · 中文 README

**团队与个人的 AI Agent 编排开发平台（云+桌面双形态）**

以 Agent 编排为核心的开发平台，提供云版（Web 服务端）与本地版（桌面客户端）两种形态。云版将模型、系统指令、知识库、MCP、SKILL 组合为 Agent，一键发布为公开访问地址，配套多租户隔离、RBAC 权限、SSE 流式对话与 Docker Compose 部署栈，依赖 MySQL+Redis+Milvus；本地版零依赖（本地 SQLite），围绕本机项目目录提供文件、Git、终端、浏览器工具面板与三档权限审批，断网可用。模型接入走 OpenAI 兼容协议，支持供应商与模型两级管理。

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

- Agent 编排：模型+指令+知识库+MCP+SKILL 组合，发布生成 UUID 公开访问地址
- RAG 知识库文档分片向量化入 Milvus，MCP 支持远程 HTTP 与本地 stdio 接入
- 本地版桌面客户端（mac/win/linux），数据仅落本地 SQLite，断网可用
- 多供应商接入 OpenAI 兼容协议，SSE 流式对话基于 Redis Stream 支持集群部署

## 适用场景

- 搭建面向团队的 Agent 应用并一键发布为公开对话入口
- 在本地桌面端让 Agent 直接操作本机项目目录（文件/终端/Git）
- 通过知识库文档构建检索增强的问答 Agent
- 基于 RBAC 与多租户隔离管理多个业务空间的 Agent

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L29: > - **云版**：以 Agent 编排为中枢，标准化扩展「MCP + SKILL + RAG」，配套多供应商、空间隔离、RBAC 权限与流式对话等工程化底座，可快速构建并一键发布 Agent。开源、开箱即用，支持集群部署与生产
> L65: - 7、多模型供应商：统一接入 OpenAI 兼容协议（Deepseek、智谱GLM、Ollama、OpenCode 等），支持供应商与模型两级管理、连通性测试与远程模型导入（区分对话 / 嵌入模型）；
> L74: - 13、Monorepo + 前后端分离：一套仓库统一托管 后端 API 与 前端 UI，统一版本与依赖管理；开发期前后端独立启动，部署期前端产物内嵌进 API jar 单包单端口发布；

## 星数曲线

```mermaid
xychart-beta
    title "xuxueli/xxl-ai 星数(近 13 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03"]
    y-axis "stars" 48 --> 87
    line [51, 57, 63, 64, 65, 69, 71, 72, 74, 77, 81, 84, 84]
```

2026-10-31 51 → 2026-12-03 84（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ad9d7afb47c4` · [字段定义](../../DATASET.md)*
