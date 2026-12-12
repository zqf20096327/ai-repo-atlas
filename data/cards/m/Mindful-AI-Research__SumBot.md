# Mindful-AI-Research/SumBot

⭐ 17 · HTML · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Mindful-AI-Research/SumBot) · [官网](https://github.com/Mindful-AI-Assistants/SumBot) · 个人维护

**接入 Slack 的 GPT-3.5 Turbo 消息摘要聊天机器人**

面向非编程用户的 AI 聊天机器人：通过 OpenAI GPT-3.5 Turbo API 对长文本生成摘要，集成 Slack 平台，用 Zapier 连接两者实现自动化——用户对消息回复 bowtie 表情即可在同一会话串中触发摘要。开发者可选地用 requirements.txt 与 python-run.py 脚本运行，需设置 OPENAI_API_KEY 与 SLACK_BOT_TOKEN 环境变量。为 Ready Tensor AI 2024 展示竞赛作品，获 Best AI Tool Innovation Award。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPT-3.5 Turbo 生成长文本摘要
- Slack 集成，bowtie 表情触发自动摘要
- Zapier 连接 Slack 与 OpenAI 的工作流
- 声明无需编程知识即可使用

## 适用场景

- 在 Slack 中对长消息回复表情即获摘要
- 商务人士快速压缩报告与沟通内容
- 学生与研究者提取学术文章要点

## 场景标签

`聊天机器人` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L18: **SumBot FreeCode** is an AI-powered chatbot, integrated with GPT-3.5 Turbo**, designed to summarize long messages 
> L56: 1. **OpenAI API**: Powers the summarization using **GPT-3.5 Turbo**, an advanced natural language model.
> L122: 3. **SumBot** will automatically summarize the message in the same thread.

## 星数曲线

```mermaid
xychart-beta
    title "Mindful-AI-Research/SumBot 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-10", "2026-12-12"]
    y-axis "stars" 16 --> 19
    line [18, 17, 17]
```

2026-11-13 18 → 2026-12-12 17（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-29 · 置信度 mid · 依据 README sha `415aa2cc5936` · [字段定义](../../DATASET.md)*
