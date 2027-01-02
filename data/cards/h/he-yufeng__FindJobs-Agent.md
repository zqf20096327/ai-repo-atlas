# he-yufeng/FindJobs-Agent

⭐ 255 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**求职者的职位爬取+简历评分+AI模拟面试工具箱**

面向求职者的全栈工具：爬取腾讯、网易、字节、Amazon 等公司职位并做结构化清洗，LLM 解析职位需求与技能标签、归类职位体系；解析 PDF/Word 简历并与职位计算匹配度、技能缺口排名；基于任意职位描述生成多轮 AI 模拟面试并输出评分与反馈报告；另含投递状态看板、CSV/ICS 导入导出、语音面试（浏览器原生语音 API）。提供离线 Demo 模式（确定性 stub LLM，无需 API key），数据存于本地 SQLite。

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

- 职位爬取→LLM 分析→技能缺口→模拟面试的完整流程，可离线重放
- AI 模拟面试：多轮提问、实时反馈、Markdown/JSON 报告导出
- 简历解析与职位匹配百分比、matched/missing skills 与 top skill gaps
- Demo 模式经确定性 stub LLM 离线运行全部功能
- 可插拔职位源接口（JobSource）与增量爬取去重

## 适用场景

- 一次性了解目标公司职位的能力要求分布
- 离线演示或评估该工具而不产生 LLM 调用费用

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L41: - **LLM analysis** — extracts education/major requirements, scores skill tags (1–5), and classifies each posting in
> L45: - **AI mock interview**: generates questions from any job description and runs a multi-turn interview with real-tim

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/FindJobs-Agent 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 241 --> 256
    line [243, 242, 243, 244, 245, 250, 251, 252, 253, 255, 255]
```

2026-12-04 243 → 2027-01-02 255（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9784b0d55d95` · [字段定义](../../DATASET.md)*
