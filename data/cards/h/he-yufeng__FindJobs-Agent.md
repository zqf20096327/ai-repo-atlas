# he-yufeng/FindJobs-Agent

⭐ 255 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**面向求职者的全栈助手：爬取职位并做 AI 分析与模拟面试**

全栈求职助手，链条为：爬取科技公司职位 → LLM 分析需求与技能 → 解析简历并计算岗位匹配度 → 基于职位描述生成多轮 AI 模拟面试并给出评分反馈，另含申请追踪看板（CSV/iCal 导入导出）与浏览器语音面试。React 前端 + Python 后端，SQLite 持久化。无 API key 时可运行离线 demo 模式，用确定性 stub LLM 与内置 56 条样例职位走通全流程。需 Python 3.10+、Node.js 18+、Chrome（Selenium 爬虫用）。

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

- 爬取腾讯/网易/字节/Amazon 等多个公司与远程招聘源，可插拔 JobSource 接口
- LLM 提取岗位要求、技能评分（1–5）与岗位分类，简历解析 PDF/Word 并算匹配百分比与技能缺口
- 基于任意职位描述的多轮 AI 模拟面试，含实时反馈、历史会话与平均分报告
- 离线 demo 模式：确定性 stub LLM，无需 API key 即可跑通全流程

## 适用场景

- 想批量收集并结构化科技公司招聘岗位
- 上传简历后查看与各岗位的技能匹配和缺口
- 针对某个 JD 进行有反馈的多轮模拟面试
- 追踪投递状态与跟进日期并导出 CSV/日历

## 场景标签

`网页抓取` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L34: Four pieces wired into one flow: a crawler pulls postings from company career sites, an LLM reads each one for requ
> L45: - **AI mock interview**: generates questions from any job description and runs a multi-turn interview with real-tim

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/FindJobs-Agent 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-28", "2026-12-31"]
    y-axis "stars" 241 --> 256
    line [243, 242, 243, 244, 245, 250, 251, 252, 253, 255]
```

2026-12-02 243 → 2026-12-31 255（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2de2ab88547b` · [字段定义](../../DATASET.md)*
