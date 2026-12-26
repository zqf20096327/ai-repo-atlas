# mrveiss/AutoBot-AI

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/mrveiss/AutoBot-AI) · [官网](https://mrveiss.github.io/AutoBot-AI/) · 个人维护

**自托管的私有 AI 平台：数据与模型留在自己的基础设施上**

AutoBot 是一个自托管的 AI 平台，分三层：Platform Core 提供聊天与流式输出、基于知识图谱的 RAG 知识库、带 provider fallback 的 LLM 网关、本地推理与治理（认证、RBAC、预算）；Service Lifecycle Manager（SLM）管理 vector DB、缓存、数据库、推理与后台 worker 的部署、运行与扩缩容，支持多机 fleet；Modules 包括 Company OS（agent-company）、Codebase Analytics、Transcriber（本地音频转录）。支持 Docker Compose 与 Ubuntu 一行安装器部署，数据全部留在自有硬件上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG 知识库 + 跨会话/模块共享的知识图谱记忆
- provider-agnostic LLM 网关，支持本地推理与 hosted 模型 fallback
- SLM 管理 deploy→operate→scale 全生命周期，支持多节点 fleet
- 可安装模块：Company OS（自主 agent-company）、Codebase Analytics、Transcriber

## 适用场景

- 在企业内部署私有 AI 平台处理文档与代码知识
- 在自有硬件上运行代码库分析与风险识别
- 本地转录音频并导出文字稿
- 为多台服务器统一部署与运维 AI 服务栈

## 场景标签

`多智能体` `知识图谱` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L34: - **How.** A small, stable Core (RAG + knowledge-graph memory, a provider-agnostic LLM gateway
> L44: 1. **Platform Core** — small, solid, and yours. Chat and streaming, a RAG knowledge
> L50:  often across several machines. The **Service Lifecycle Manager (SLM)** owns the full

## 星数曲线

```mermaid
xychart-beta
    title "mrveiss/AutoBot-AI 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-26"]
    y-axis "stars" 43 --> 51
    line [44, 45, 46, 47, 48, 49, 50, 50]
```

2026-11-27 44 → 2026-12-26 50（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bfee20e07f84` · [字段定义](../../DATASET.md)*
