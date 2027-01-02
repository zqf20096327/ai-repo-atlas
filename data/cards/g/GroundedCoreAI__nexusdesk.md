# GroundedCoreAI/nexusdesk

⭐ 181 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/GroundedCoreAI/nexusdesk) · [官网](https://groundedcoreai.github.io/nexusdesk/) · 组织维护 · 中文 README

**自托管企业 Agent 运行平台，首个应用为 AI 客服**

以 AI 员工为执行单元的企业 AI 运营平台，围绕 ReAct Agent 与 Harness 工程构建：Agent Runtime 提供配置发布、上下文记忆、任务状态、工具调用与执行记录；扩展架构覆盖模型网关、工具集成、知识与检索、记忆、渠道与开放接口。首个完整参考应用是 AI 客服，含知识问答、业务工具、人工接管、工单起草。默认部署仅需 PostgreSQL，Demo 提供单 Docker 镜像，README 声明项目仍在开发、尚未开箱即用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 异步 LangGraph ReAct 循环执行推理与工具调用
- Harness 工程提供任务管理、权限约束、人工协作与审计
- 模型网关统一管理 Chat/Embedding/Rerank/OCR/语音模型接入
- 消息渠道覆盖企业微信、微信客服、飞书、钉钉、Slack、Telegram、Discord

## 适用场景

- 自托管搭建企业 AI 客服并接入现有消息渠道
- 基于企业知识库提供问答与检索服务
- 对高风险 AI 操作配置人工确认与审计
- 统一管理多种模型服务的接入与配置

## 场景标签

`Agent 框架` `聊天机器人` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: **NexusDesk is an open-source, self-hostable, and extensible enterprise AI operations platform.**
> L77: |Agent configuration and execution|Configure, publish, and roll back agents; run reasoning and tool calls through a
> L90: |Model gateway|Centrally manage connections and versioned profiles for Chat, Embedding, Rerank, OCR, and speech mod

## 星数曲线

```mermaid
xychart-beta
    title "GroundedCoreAI/nexusdesk 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 177 --> 202
    line [199, 200, 186, 179, 180, 181, 181]
```

2026-12-04 199 → 2027-01-02 181（-18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2e06ffc61d49` · [字段定义](../../DATASET.md)*
