# Autobricks-AI/Arlo-AI-Desktop

⭐ 27 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/Autobricks-AI/Arlo-AI-Desktop) · [官网](https://arlo.autobricks.ai) · 组织维护

**自托管 AI 客服机器人：基于自有文档与数据库带引用作答**

面向中小企业的自托管客服与销售问答系统。用户将其指向自有文档与网站，它通过网页组件、Telegram、WhatsApp、Gmail/Outlook 等渠道回复客户，每条答案附引用出处，并可在需要时转接人工。全部数据与对话存储在本地 Postgres 数据库中，不上传文档。支持关键词与向量检索、扫描 PDF 的 OCR、可编写的护栏、学习模式与对话收件箱。模型接入需自备 API key，无模型时问题转人工。提供桌面安装包、npm 与 Docker 三种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多渠道接入（网页组件/Telegram/WhatsApp/Gmail/Outlook），统一收件箱与人工接管
- 答案附引用出处，支持置信度下限与人工转接
- 数据全部存于本机 Postgres，含 pgvector 向量检索与来源追溯
- 从已结束对话中提出所学内容供人工批准，形成可引用的知识条目

## 适用场景

- 让客服机器人基于公司文档回答客户咨询
- 在多渠道统一管理客户对话并随时人工接管
- 数据不出本机的自托管客服部署（笔记本/服务器/NAS）

## 场景标签

`聊天机器人` `RAG` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L6: Point Arlo at your documents and your website. It answers customers on whatever channel
> L9: Postgres database on your hardware: nothing is uploaded, and the only thing that leaves is
> L62: |Or a key from OpenAI, Anthropic, Google and others, or a model on your own computer|✓|–|

## 星数曲线

```mermaid
xychart-beta
    title "Autobricks-AI/Arlo-AI-Desktop 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-21 27 → 2026-12-20 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e90eec8fadd7` · [字段定义](../../DATASET.md)*
