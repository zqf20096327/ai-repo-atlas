# he-yufeng/FindJobs-Agent

⭐ 252 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**求职者的 LLM 工具集：爬职位、解析简历、AI 模拟面试**

全栈求职助手，流程为：爬取各大科技公司职位 → LLM 提取要求与技能标签并归入职位分类 → 解析 PDF/Word 简历并计算匹配百分比与技能差距 → 基于职位描述运行多轮 AI 模拟面试并给出实时反馈（支持浏览器语音朗读与识别）。含投递状态看板、CSV/iCal 导出、SQLite 持久化与增量爬取。提供 demo 模式用确定性桩 LLM 离线运行全部流程，无需 API key。安装需 Python 3.10+、Node.js 18+，Selenium 爬虫另需 Chrome。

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

- 爬取腾讯、网易、字节、Amazon 等公司职位并做 LLM 技能分析与分类
- 简历解析与职位匹配百分比计算、top-10 技能差距汇总
- 基于任意职位描述生成多轮 AI 模拟面试，支持语音朗读与语音输入
- demo 模式（FINDJOBS_DEMO=1）离线运行，内置 56 条样例职位与确定性桩 LLM

## 适用场景

- 批量抓取科技公司招聘信息并按技能匹配度排序筛选
- 上传简历查看与目标职位的匹配度和技能缺口
- 针对某个职位描述做多轮 AI 模拟面试练习
- 用看板跟踪投递状态与跟进日期并导出 CSV/日历

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L41: - **LLM analysis** — extracts education/major requirements, scores skill tags (1–5), and classifies each posting in
> L45: - **AI mock interview** — generates questions from any job description and runs a multi-turn interview with real-ti

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/FindJobs-Agent 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 241 --> 253
    line [243, 242, 243, 244, 245, 250, 251, 252, 252]
```

2026-11-25 243 → 2026-12-24 252（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cead3a79c59c` · [字段定义](../../DATASET.md)*
