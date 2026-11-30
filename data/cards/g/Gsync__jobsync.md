# Gsync/jobsync

⭐ 1,565 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Gsync/jobsync) · [官网](https://jobsync.ca) · 个人维护

**自托管求职追踪器：AI 简历审阅、岗位匹配与自动发现**

自托管的求职搜索助手，核心是应用追踪（公司、职位、日期、状态）加 AI 功能：简历审阅打分、简历-岗位匹配评分、生成求职信、从 PDF/Word 导入简历并抽取结构化数据、定时抓取 Greenhouse/Lever/Ashby 职位板并按简历匹配。数据存本地服务器，AI 可经 Ollama 等本地运行或接入云 API key。以 Docker Compose 部署，暴露 MCP 服务器供 Claude Desktop 等 agent 写入职位与题目，附带 REST API 与用量统计。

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

- AI 简历审阅、岗位匹配评分与求职信生成，结果保存可回看
- 定时抓取 Greenhouse/Lever/Ashby 职位板（内置 2400+/1160+/1860+ 公司目录），无需 API key
- MCP 服务器：Claude Desktop 等代理可添加职位与面试题并自动去重
- 聊天助手作用域受限，粘贴的职位描述按不可信文本处理

## 适用场景

- 用一个面板记录和管理全部求职申请、面试轮次与人脉
- 让 AI 按我的简历给新职位打匹配分并写求职信
- 定时监控目标公司职位板，合适的 openings 自动送上门
- 通过 Claude Desktop 对话直接把看到的职位录入追踪系统

## 场景标签

 · 领域:求职/个人效率工具

## 证据(README 行号)

> L16: Track every application, get AI resume reviews and job matches, and discover new openings automatically — **free, o
> L31: - **Local AI, no API costs:** run models on your own machine with Ollama or any OpenAI-compatible server such as oM
> L49: - **AI Assistant:** A docked chat that reviews resumes, scores job matches, writes cover letters and adds jobs you 

## 星数曲线

```mermaid
xychart-beta
    title "Gsync/jobsync 星数(近 22 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1435 --> 1576
    line [1465, 1471, 1473, 1475, 1480, 1483, 1446, 1517, 1524, 1525, 1526, 1528, 1531, 1532, 1535, 1537, 1540, 1549, 1557, 1559, 1561, 1565]
```

2026-10-28 1,465 → 2026-11-30 1,565（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3878c062411a` · [字段定义](../../DATASET.md)*
