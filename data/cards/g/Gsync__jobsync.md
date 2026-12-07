# Gsync/jobsync

⭐ 1,577 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Gsync/jobsync) · [官网](https://jobsync.ca) · 个人维护

**自托管求职追踪应用：AI 简历评审、职位匹配与自动发现**

自托管的求职管理工具，覆盖申请记录、简历存储与 PDF 导出、面试时间线、联系人、公司页、任务与活动统计。AI 部分包括：简历评审与评分、职位匹配打分、求职信生成、从粘贴的职位描述提取结构化入职条目，以及定时抓取 Greenhouse/Lever/Ashby 职位板并做 AI 匹配。模型可通过 Ollama 等本地运行时或云端 API key 接入；内置 AI 使用量统计。通过 docker compose 部署，数据保留在用户自己的服务器上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 简历评审、职位匹配评分与求职信生成，结果随简历/职位保存
- 定时抓取 Greenhouse/Lever/Ashby 职位板并自动 AI 匹配
- 内置 MCP 服务器，Claude Desktop 等 agent 可直接添加职位与问题
- AI 使用量面板按 provider/模型/功能统计 token 与失败

## 适用场景

- 集中管理求职申请、面试轮次与联系人，替代电子表格
- 用本地模型免费做简历评审和职位匹配度打分
- 让 AI agent 在浏览职位时顺手把职位录入追踪系统

## 场景标签

 · 领域:求职/效率工具

## 证据(README 行号)

> L3:  The self-hosted job search assistant with AI-powered resume review, job matching, and automated discovery
> L49: - **AI Assistant:** A docked chat that reviews resumes, scores job matches, writes cover letters and adds jobs you 
> L112: - **Resume review** — a full review of any of your resumes, with scores and written feedback, saved to the resume 

## 星数曲线

```mermaid
xychart-beta
    title "Gsync/jobsync 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1433 --> 1590
    line [1446, 1517, 1524, 1525, 1526, 1528, 1531, 1532, 1535, 1537, 1540, 1549, 1557, 1559, 1561, 1565, 1567, 1568, 1570, 1575, 1577, 1577]
```

2026-11-07 1,446 → 2026-12-07 1,577（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `46eedf91d88a` · [字段定义](../../DATASET.md)*
