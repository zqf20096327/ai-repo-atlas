# he-yufeng/FindJobs-Agent

⭐ 255 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**面向求职者的职位抓取、简历匹配与 AI 模拟面试工具**

全栈求职助手：爬取腾讯、网易、字节、Amazon 等公司招聘页职位，用 LLM 抽取要求与技能标签并归入职位分类，解析 PDF/Word 简历并计算匹配百分比与技能缺口，同时可基于任意职位描述生成多轮模拟面试并输出评分与反馈报告。提供 React 前端与 Flask 风格 API 后端，SQLite 持久化，含离线 demo 模式（确定性 stub LLM，无需 API key）、语音朗读/语音输入面试与应用追踪看板。运行需 Python 3.10+、Node.js 18+，Selenium 爬虫需 Chrome。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 职位爬取→LLM 分析→简历匹配→模拟面试的完整流程
- 离线 demo 模式使用确定性 stub LLM，无需 API key
- 基于浏览器原生语音合成与识别的语音面试
- 支持 20+ 职位来源适配器与可插拔 JobSource 接口

## 适用场景

- 抓取并结构化科技公司职位，查看与简历的匹配度和技能缺口
- 针对某个职位描述进行多轮 AI 模拟面试并获得反馈报告
- 用看板追踪投递状态、跟进日期并导出 CSV/日历

## 场景标签

`网页抓取` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L45: - **AI mock interview**: generates questions from any job description and runs a multi-turn interview with real-tim

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/FindJobs-Agent 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 241 --> 256
    line [243, 242, 243, 244, 245, 250, 251, 252, 253, 255, 255]
```

2026-12-03 243 → 2027-01-01 255（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2706e6e12690` · [字段定义](../../DATASET.md)*
