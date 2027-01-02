# sentdm-examples/ai-support-agent

⭐ 14 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sentdm-examples/ai-support-agent) · [官网](https://docs.sent.dm) · 组织维护

**短信/WhatsApp 客服 AI 代理示例：模型回答+人工转接+护栏**

基于 Sent SDK、FastAPI 与 MCP server 的开源示例工程：客户短信先经代码规则（STOP/HELP、敏感主题、退款限额），再由 LLM 基于 facts 文件回答并通过工具调用 lookup_order 查订单、hand_off 转人工，每条模型回复经代码检查后才发送；涉及 WhatsApp 24 小时窗口、静默时段、发送上限与幂等键等约束由代码而非提示词承载。可离线运行 python scripts/demo.py 体验，配 1373 项 pytest 与 316 项 Playwright 测试记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代码级护栏：STOP 词、24 小时窗口、静默时段、发送上限与回复检查均在代码而非提示词中
- LLM 通过 lookup_order 与 hand_off 两个工具查询订单与转人工，手机号取自签名 webhook 而非模型
- 针对每个限制的 prompt injection 测试（docs/prompt-injection.md）
- 无 Sent 账号与模型 key 即可离线运行演示

## 适用场景

- 作为搭建短信/WhatsApp AI 客服的起点模板
- 为客服机器人接入订单查询与人工转接流程
- 学习 prompt injection 防护与回复检查的落地写法

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: An open source example of an AI customer support agent for SMS and WhatsApp: an LLM answers from a facts file, looks
> L44: 4. The model gets the rules, the facts, the last six messages of the thread and the text. It may call `lookup_order
> L98: The Sent MCP server (`https://mcp.sent.dm/mcp`) lets an AI client read your Sent account. Here it serves the staff 

## 星数曲线

```mermaid
xychart-beta
    title "sentdm-examples/ai-support-agent 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 15
    line [5, 6, 7, 12, 14, 14]
```

2026-12-23 5 → 2027-01-02 14（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `1801f7e0d6f8` · [字段定义](../../DATASET.md)*
