# he-yufeng/FindJobs-Agent

⭐ 244 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**求职者用的 LLM 工具包：爬职位、析技能、AI 模拟面试**

全栈求职助手：爬取科技公司职位（腾讯/字节/网易/亚马逊等公开 API，Selenium 适配器可选），LLM 解析学历/专业要求、按 1–5 打分技能标签并归类职业分类；解析 PDF/Word 简历并计算职位-简历匹配度；可从任意职位描述生成多轮模拟面试并实时反馈；带 React 前端、SQLite 持久化、投递跟踪看板与增量爬取。提供离线 Demo 模式（FINDJOBS_DEMO=1），用确定性桩 LLM 免 API key 跑通全流程。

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

- 职位爬取→LLM 分析→技能缺口→模拟面试的完整流水线
- Demo 模式离线运行，无需 API key，内置 54 条样例职位
- 可插拔 JobSource 接口接入自定义数据源（freehire/Remotive 内置）
- PDF/Word 简历解析与职位-简历匹配百分比计算

## 适用场景

- 爬取并结构化各大厂招聘信息，生成技能标签数据
- 上传简历找出技能缺口并计算职位匹配度
- 针对某个 JD 进行带实时反馈的多轮模拟面试
- 在看板上跟踪投递状态与后续跟进日期

## 场景标签

`网页抓取` `聊天机器人` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L41: - **LLM analysis** — extracts education/major requirements, scores skill tags (1–5), and classifies each posting in
> L44: - **AI mock interview** — generates questions from any job description and runs a multi-turn interview with real-ti

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/FindJobs-Agent 星数(近 9 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 241 --> 247
    line [246, 245, 244, 243, 242, 243, 242, 243, 243]
```

2026-11-13 246 → 2026-12-12 243（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c20882f08179` · [字段定义](../../DATASET.md)*
