# vgartg/TG-Bot-with-DeepSeek-API-Integration

⭐ 11 · Python · MIT · 推送 2026-05-22 · [GitHub](https://github.com/vgartg/TG-Bot-with-DeepSeek-API-Integration) · [官网](https://t.me/skoraya_uridicheskaya_bot) · 个人维护

**Telegram 民法问答机器人：DeepSeek 生成回答+付费配额管理**

一个端到端练习项目形态的 Telegram 机器人，用 DeepSeek chat completion API 按需回答民法问题。用户先获得 4 次免费提问，之后可单次付费提问（支持附带 PDF/DOCX/TXT 文档）或购买两周/一月/三月订阅，支付经 YooKassa 走 Telegram 原生发票流程。机制上含 SQLAlchemy 用户状态持久化、付费请求收据与管理员面板、文件上传失败时回退本地文本提取、长回答按 4096 字符拆分为多条消息。需 Python 3.11+ 及三个令牌（Telegram、DeepSeek、YooKassa）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DeepSeek chat completion 集成生成回答，支持远程文件上传并回退 pdfplumber/PyPDF2/python-docx 本地提取
- YooKassa 支付经 Telegram 原生发票流程：单次付费与两周/一月/三月订阅
- SQLAlchemy 用户状态模型与管理员收据核销面板
- ConversationHandler 状态机管理多步交互流程

## 适用场景

- 向 Telegram 机器人提问民法问题获取 AI 回答
- 上传法律文档并针对内容提问
- 练习 asyncio Telegram 机器人 + LLM API + 支付的完整集成

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9: A pet project to practice building a real-world Telegram bot end to end: a long-running asyncio app, a SQLAlchemy-ba
> L13: Bot that answers civil-law questions on demand. Users start with four free questions, then either buy one-off paid 

## 星数曲线

```mermaid
xychart-beta
    title "vgartg/TG-Bot-with-DeepSeek-API-Integration 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-30 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5a250d3112ae` · [字段定义](../../DATASET.md)*
