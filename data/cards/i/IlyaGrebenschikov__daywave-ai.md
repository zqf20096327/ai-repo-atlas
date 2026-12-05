# IlyaGrebenschikov/daywave-ai

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-04 · [GitHub](https://github.com/IlyaGrebenschikov/daywave-ai) · 个人维护

**开源个人 AI 助手 Web 应用：整合日历上下文规划一天**

基于 FastAPI 的模块化单体 Web 应用，从用户已使用的服务（如 Google Calendar）读取上下文，支持基于真实数据回答日程问题、查找空闲时段、执行经用户确认的外部操作，以及按计划运行的自动化（如每日简报），并经 Telegram 送达通知。关键机制：每次 agent 运行留痕（模型、工具调用、参数、错误），外部动作需绑定具体提议的显式确认与幂等键。限制：处于早期开发阶段，日历/聊天/自动化端点尚未实现，部分界面使用本地 mock 数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次 agent 运行留痕：模型、工具调用、参数、状态与时长
- 变更外部数据的动作需显式确认并带幂等键
- 自研受控 agent 循环，不依赖 LangChain/LangGraph
- Docker Compose 一键启动全栈（PostgreSQL + Redis）

## 适用场景

- 早晨获取今日会议、邮件与任务的摘要
- 基于真实日历事件询问日程安排
- 查找空闲时段并获得会议建议
- 定时运行每日简报自动化并通过 Telegram 接收

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: DayWave is an open-source personal AI assistant web application. It takes context from the services you already use,
> L35: - One LLM provider behind an own abstraction; one agent with a limited tool-calling loop.
> L43: Visual agent/graph builders, multi-agent systems, arbitrary code execution, full email sending, RAG over arbitrary 

## 星数曲线

```mermaid
xychart-beta
    title "IlyaGrebenschikov/daywave-ai 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d6c8c6853df0` · [字段定义](../../DATASET.md)*
