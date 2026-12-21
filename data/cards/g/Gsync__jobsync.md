# Gsync/jobsync

⭐ 1,604 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Gsync/jobsync) · [官网](https://jobsync.ca) · 个人维护

**自托管的求职助手：追踪申请、AI 简历评审与职位匹配**

面向求职者的自托管 Web 应用：以申请追踪为核心，记录职位、公司、面试轮次、联系人、任务与时间线，并内置 PDF/Word 简历导入导出。AI 部分包括简历评审打分、职位匹配评分、求职信生成、从职位描述抽取结构化职位信息，以及定时抓取公司职位板并自动匹配。AI 通过 Ollama、任意 OpenAI 兼容服务器或云端 API key 接入，数据保留在用户自己的服务器上；通过 Docker Compose 部署，默认捆绑 Postgres。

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

- 简历评审、职位匹配评分、求职信生成均在站内聊天面板完成
- 支持本地模型（Ollama/llama.cpp/LM Studio）或云 API key
- 定时自动化：按计划搜索公司职位板并 AI 匹配简历
- 提供 MCP 服务器供 Claude Desktop 等客户端读写职位与简历

## 适用场景

- 把散落在表格和笔记里的申请记录集中到一处管理
- 投递前用 AI 给简历与目标职位打匹配分
- 本地跑模型，避免简历内容上传到第三方
- 定时自动发现公司官网的新职位并筛选

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L16: Track every application, get AI resume reviews and job matches, and discover new openings automatically — **free, o
> L31: - **Local AI, no API costs:** run models on your own machine with Ollama or any OpenAI-compatible server such as oM
> L49: - **AI Assistant:** A docked chat that reviews resumes, scores job matches, writes cover letters, adds jobs you pas

## 星数曲线

```mermaid
xychart-beta
    title "Gsync/jobsync 星数(近 22 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1534 --> 1610
    line [1540, 1549, 1557, 1559, 1561, 1565, 1567, 1568, 1570, 1575, 1577, 1581, 1585, 1588, 1591, 1592, 1594, 1597, 1600, 1601, 1604, 1604]
```

2026-11-22 1,540 → 2026-12-21 1,604（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7e20886c179a` · [字段定义](../../DATASET.md)*
