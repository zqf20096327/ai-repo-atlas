# GroundedCoreAI/nexusdesk

⭐ 179 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/GroundedCoreAI/nexusdesk) · [官网](https://groundedcoreai.github.io/nexusdesk/) · 组织维护 · 中文 README

**自托管企业 AI 员工运行平台，首个应用为 AI 客服**

以 AI 员工为执行单元的企业级 Agent 平台：Agent Runtime 通过异步 LangGraph ReAct 循环执行推理与工具调用，Harness 工程层提供任务管理、权限约束、人工协作与执行审计；扩展架构覆盖模型网关、知识检索、记忆、渠道接入与开放接口。首个完整参考应用为 AI 客服，覆盖知识问答、工单与人工接管。默认部署仅需 PostgreSQL，运行时默认关键词检索，Milvus 向量检索尚未端到端验证，目前仅支持 Docker Compose，尚非开箱即用的生产就绪状态。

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

- 异步 LangGraph ReAct 执行循环 + Harness 工程约束（权限/审计/人工协作）
- 模型网关统一管理 Chat/Embedding/Rerank/OCR/语音模型的连接与版本
- 单一 Docker 镜像快速演示，默认部署仅需 PostgreSQL
- 接入 WeCom、微信客服、飞书、钉钉、Slack、Telegram、Discord 等渠道

## 适用场景

- 自托管搭建企业 AI 客服，接入知识库与业务系统工具
- 在消息渠道中交付带人工接管与审计的 Agent 能力
- 统一管理多类模型服务与知识文档版本

## 场景标签

`Agent 框架` `聊天机器人` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: **NexusDesk is an open-source, self-hostable, and extensible enterprise AI operations platform.**
> L77: |Agent configuration and execution|Configure, publish, and roll back agents; run reasoning and tool calls through a

## 星数曲线

```mermaid
xychart-beta
    title "GroundedCoreAI/nexusdesk 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-27", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 177 --> 202
    line [198, 200, 199, 200, 186, 179, 179]
```

2026-11-22 198 → 2026-12-21 179（-19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a0752e88c40f` · [字段定义](../../DATASET.md)*
