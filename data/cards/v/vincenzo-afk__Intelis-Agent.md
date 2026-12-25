# vincenzo-afk/Intelis-Agent

⭐ 29 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/vincenzo-afk/Intelis-Agent) · [官网](https://intelis-agent.vercel.app) · 个人维护

**定时运行的网页研究 agent，产出可溯源情报报告**

全栈研究应用：用户以自然语言描述研究目标、选择 Web/RSS/NewsAPI 来源并配置 cron 表达式，服务器按计划执行研究流水线，用 LLM 做信号提取、发现分析、报告综合与语义检索，持久化发现及评分、来源 URL、验证状态。Ask Mode 基于已存储发现回答并附引用。需 Node.js 22、pnpm、Turso/libSQL 数据库及 Groq 或 OpenRouter API key；仓库无 Dockerfile，自动调度依赖部署环境的定时器集成。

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

- 按 cron 定时或手动运行研究流水线，LLM 分析并生成摘要/简报/警报报告
- 发现可溯源：保留来源 URL、摘要、质量/相关性/可信度/新颖度评分与验证状态
- Ask Mode 基于存储发现作答并附引用，支持会话历史
- 应用内通知与可选 Resend 邮件投递，PDF/CSV 导出

## 适用场景

- 定时监控某领域动态并自动生成情报报告
- 追踪关注的公司、人物或话题的变化趋势
- 基于已收集发现做带引用的问答

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: > A self-running research agent that monitors the web on a schedule, verifies findings with LLM analysis, and delive
> L19: Intelis-Agent is a full-stack research application. A user describes a research objective in natural language, sele
> L27: - LLM-backed task-signal derivation, finding analysis, report synthesis, semantic retrieval, and Ask Mode through G

## 星数曲线

```mermaid
xychart-beta
    title "vincenzo-afk/Intelis-Agent 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-26 29 → 2026-12-25 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1e7d2e76f020` · [字段定义](../../DATASET.md)*
