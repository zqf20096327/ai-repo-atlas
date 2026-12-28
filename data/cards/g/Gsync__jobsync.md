# Gsync/jobsync

⭐ 1,623 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Gsync/jobsync) · [官网](https://demo.jobsync.ca) · 个人维护

**自托管求职助手：AI 简历评审、职位匹配与申请追踪**

自托管的求职管理应用，以 Docker 部署：追踪申请记录、简历、面试、联系人、任务与公司页面，并提供监控面板、数据备份与 REST API。AI 部分包括简历评审、职位与简历匹配打分、求职信生成、自动职位发现，以及面向 Claude Desktop 等代理的 MCP 服务端。默认走 Ollama 本地模型，也支持任何 OpenAI 兼容服务或云厂商 API key；多模型需支持结构化输出与工具调用，多用户共享 AI 服务时响应会变慢。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 助手侧栏：简历评审、职位匹配打分、求职信生成、粘贴即录入职位
- 默认 Ollama 本地运行，兼容 OpenAI 兼容服务（LM Studio、llama.cpp、vLLM 等）与云厂商
- 浏览器扩展将正在浏览的职位与简历匹配并保存
- MCP 服务端供 Claude Desktop 等代理读写职位与简历

## 适用场景

- 把求职申请、面试轮次与联系人集中在自托管系统里管理
- 用本地模型给简历做评审并自动匹配公司职位列表
- 通过 REST API 或 MCP 让自己的脚本/代理录入与打分职位

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L17: Track every application, get AI resume reviews and job matches, and discover new openings automatically — **free, o
> L36: - **Application Tracker:** Record every application with its company, title, dates and current status.
> L52: - **AI Assistant:** A docked chat that reviews resumes, scores job matches, writes cover letters, adds jobs you pas

## 星数曲线

```mermaid
xychart-beta
    title "Gsync/jobsync 星数(近 24 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1555 --> 1629
    line [1561, 1565, 1567, 1568, 1570, 1575, 1577, 1581, 1585, 1588, 1591, 1592, 1594, 1597, 1600, 1601, 1604, 1609, 1608, 1611, 1615, 1618, 1620, 1623]
```

2026-11-29 1,561 → 2026-12-28 1,623（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2690001fe700` · [字段定义](../../DATASET.md)*
