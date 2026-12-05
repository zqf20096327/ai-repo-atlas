# GroundedCoreAI/nexusdesk

⭐ 199 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/GroundedCoreAI/nexusdesk) · [官网](https://groundedcoreai.github.io/nexusdesk/) · 组织维护 · 中文 README

**自托管企业 AI 员工运行平台，首个应用为 AI 客服**

以「AI 员工」为执行单元的开源自托管企业平台：Agent Runtime 提供基于 LangGraph 的 ReAct 推理循环、任务状态与执行记录；Harness Engineering 提供权限约束、人机协作与审计边界。首个完整参考应用是 AI 客服，覆盖知识检索、工具调用、工单起草与会话接管。默认部署仅需 PostgreSQL，Quickstart 镜像使用模拟模型，官方声明尚未达到开箱生产就绪。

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

- 基于 LangGraph ReAct 循环的 Agent Runtime，含配置发布回滚与执行记录
- Harness 工程层提供权限、执行边界、人机协作与审计
- 模型网关统一管理 Chat/Embedding/Rerank/OCR/语音模型连接
- 接入 WeCom、微信客服、飞书、钉钉、Slack 等消息平台

## 适用场景

- 自托管搭建企业 AI 客服，接入已有消息渠道
- 用知识库问答结合工单与人工接管处理客户请求
- 需要权限与审计边界的 Agent 任务执行场景

## 场景标签

`聊天机器人` `RAG` `文档问答` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: **NexusDesk is an open-source, self-hostable, and extensible enterprise AI operations platform.**
> L70: |Agent configuration and execution|Configure, publish, and roll back agents; run reasoning and tool calls through a
> L204: |Model access|Any OpenAI-compatible service; Chat / Embedding / Rerank / OCR / speech|

## 星数曲线

```mermaid
xychart-beta
    title "GroundedCoreAI/nexusdesk 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-25", "2026-11-27", "2026-12-05"]
    y-axis "stars" 87 --> 210
    line [154, 97, 197, 198, 200, 199, 199]
```

2026-11-02 154 → 2026-12-05 199（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `05b4d4784e09` · [字段定义](../../DATASET.md)*
