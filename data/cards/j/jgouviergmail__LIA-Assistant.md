# jgouviergmail/LIA-Assistant

⭐ 80 · Python · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/jgouviergmail/LIA-Assistant) · [官网](https://lia.jeyswork.com/) · 个人维护

**自托管个人 AI 助手：整合邮件/笔记并准备下一步行动**

LIA 是一个自托管的多 agent 对话助手，用 LangGraph 编排，带 Human-in-the-Loop 审批流程。它聚合邮件、会议笔记与未完成承诺，生成会话简报、邮件草稿供用户审阅后发送；提供长期记忆提取、个人文档库（pgvector+BM25 混合检索、OCR）、20+ 格式文档索引与会议记录。以引导式 install.sh 安装，需 Docker Compose，支持 LAN 或生产部署（含 Raspberry Pi ARM64 多架构镜像）。AGPL v3 许可，安装时需 Anthropic 与 DeepSeek 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 编排的多 agent 助手，邮件草稿等操作需人工审批
- 长期记忆提取、个人画像与多层个人日志（ADR 文档驱动）
- 个人知识空间：20+ 格式文档、pgvector+BM25 混合检索、OCR
- 引导式安装器支持 LAN/反向代理/Caddy 托管 HTTPS 三种暴露方式

## 适用场景

- 把邮件、会议记录和待办聚合起来，为下一次谈话准备简报
- 自托管一个数据不出自己服务器的家庭 AI 助手平台
- 用带审批流程的助手起草并审核邮件与回复

## 场景标签

`AI 助手` `聊天机器人` `RAG` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L4: This free, open-source, self-hosted AI assistant brings your emails, meeting notes and open commitments into view, t
> L10: LIA brings these two worlds together and creates her own category: a personal, family and sovereign AI platform fro
> L159: |Act, under your control|Orchestration, approvals, calls, creation, browser work and tickets|

## 星数曲线

```mermaid
xychart-beta
    title "jgouviergmail/LIA-Assistant 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-29"]
    y-axis "stars" 74 --> 81
    line [76, 78, 79, 75, 79, 80, 80]
```

2026-10-27 76 → 2026-11-29 80（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6207602f4806` · [字段定义](../../DATASET.md)*
