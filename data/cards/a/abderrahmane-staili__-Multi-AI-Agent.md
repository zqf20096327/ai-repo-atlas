# abderrahmane-staili/-Multi-AI-Agent

⭐ 29 · MIT · 推送 2026-08-18 · [GitHub](https://github.com/abderrahmane-staili/-Multi-AI-Agent) · 个人维护

**基于 n8n 的餐厅多 Agent 客服工作流（Telegram 接入）**

以 n8n 工作流形式构建的餐厅客服自动化系统：Supervisor Agent 负责意图识别与请求路由，Support Agent 用 RAG 从 Supabase 向量库检索菜单与价格并回答顾客提问，CRM Agent 采集顾客信息并确认订单，确认后的订单自动写入 Google Sheets，会话历史存于 PostgreSQL。用户通过 Telegram Bot 交互，支持阿拉伯语客服。安装步骤为克隆仓库、将工作流导入 n8n、配置各项凭据后激活。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Supervisor Agent 做意图识别与请求路由的多 Agent 架构
- Support Agent 基于 Supabase Vector Store 的 RAG 检索回答
- 确认订单自动写入 Google Sheets，会话记忆存 PostgreSQL
- 通过 Telegram Bot 交互，支持阿拉伯语客服

## 适用场景

- 餐厅用 Telegram Bot 自动回答菜单与价格咨询
- 自动化收集顾客信息并记录确认订单
- 作为 n8n 多 Agent 工作流的学习参考模板

## 场景标签

`多智能体` `工作流自动化` `RAG` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3: A production-ready Multi-AI Agent workflow built with **n8n** that automates restaurant customer support through spe
> L16: The Supervisor Agent acts as the orchestrator, routing each customer request to the appropriate specialized AI agen
> L22: - 📚 RAG-powered Support Agent

## 星数曲线

```mermaid
xychart-beta
    title "abderrahmane-staili/-Multi-AI-Agent 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-31 29 → 2027-01-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `af322a53e815` · [字段定义](../../DATASET.md)*
