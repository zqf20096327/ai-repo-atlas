# KHALEDNOAMAN/HelpDesk-AI

⭐ 20 · Python · NOASSERTION · 推送 2026-11-08 · [GitHub](https://github.com/KHALEDNOAMAN/HelpDesk-AI) · 个人维护

**基于 Flask 的智能客服聊天机器人，含工单管理与 FAQ 知识库**

单文件 Flask 应用，用于自动化处理常规客服咨询：用户消息优先经 Groq 的 Llama 3 API 生成对话回复，未配置 API key 时回退到本地关键词 FAQ 匹配。每条消息实时计算优先级（Low/Medium/High/Critical）、类别与情感，无法解决的问题转为带状态跟踪的工单。数据存储在内存中，重启后 FAQ 与工单重置，尚无数据库。提供 REST API 与三面板仪表盘，前端嵌入 Flask 模板，无需单独构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Groq Llama 3 对话回复，无 API key 时本地 FAQ 匹配回退
- 每条消息实时输出优先级、类别与情感分析
- 未解决问题自动转为工单并提供统计接口
- 四个 REST API 端点（chat/faq/tickets/stats）

## 适用场景

- 为客服团队自动应答计费、账户、技术类常见问题
- 将机器人无法解决的咨询转为优先级工单流转
- 在仪表盘中实时查看消息的优先级与情感分析

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: HelpDesk AI is a single-file Flask app that automates routine customer-support inquiries and routes anything it can'
> L23: - **Priority & Sentiment Detection:** Each message is scored for priority (Low/Medium/High/Critical), category, and

## 星数曲线

```mermaid
xychart-beta
    title "KHALEDNOAMAN/HelpDesk-AI 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 13 --> 21
    line [14, 15, 16, 17, 18, 20, 20]
```

2026-12-10 14 → 2026-12-23 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `e52a108a7681` · [字段定义](../../DATASET.md)*
