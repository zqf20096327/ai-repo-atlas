# mrveiss/AutoBot-AI

⭐ 46 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/mrveiss/AutoBot-AI) · [官网](https://mrveiss.github.io/AutoBot-AI/) · 个人维护

**自托管的私有 AI 平台：数据留在自己机器上的对话与知识库**

AutoBot 是可部署在自有基础设施上的 AI 平台，分三层：Platform Core（多轮对话、基于知识图谱的 RAG 知识库、带 provider 路由与 fallback 的 LLM 网关、本地推理、RBAC 等治理机制）、Service Lifecycle Manager 管理层（负责 vector DB、缓存、数据库、推理与 worker 的 deploy/operate/scale）、以及可安装模块（Company OS 多智能体组织、Codebase Analytics、Transcriber 本地转录）。通过 Ubuntu 一键脚本或 Docker Compose 部署，模型可走内置 Ollama 容器或配置 Anthropic 等 API。合规目标声明为 working towards，未声称已获认证。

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

- RAG 知识库与跨会话/模块共享的知识图谱记忆
- LLM 网关支持任意模型接入、provider 路由与 fallback，可本地推理
- SLM 管理层负责多机栈的部署、运维、扩缩与证书轮换
- 模块化扩展：Company OS、Codebase Analytics、Transcriber

## 适用场景

- 在企业内网部署私有对话助手与知识库，数据不出自有硬件
- 用 SLM 在多台服务器上统一运维 AI 基础设施栈
- 本地转录音频并导出文稿
- 定义一组 AI agent 组成的虚拟团队按目标自主工作

## 场景标签

`RAG` `知识图谱` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L34: - **How.** A small, stable Core (RAG + knowledge-graph memory, a provider-agnostic LLM gateway
> L44: 1. **Platform Core** — small, solid, and yours. Chat and streaming, a RAG knowledge
> L116: AutoBot is a **self-hosted AI platform**: conversational AI, a private knowledge base,

## 星数曲线

```mermaid
xychart-beta
    title "mrveiss/AutoBot-AI 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-30", "2026-12-05", "2026-12-07"]
    y-axis "stars" 16 --> 48
    line [18, 39, 41, 42, 44, 45, 46, 46]
```

2026-11-07 18 → 2026-12-07 46（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3b3740e63914` · [字段定义](../../DATASET.md)*
