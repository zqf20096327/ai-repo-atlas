# he-yufeng/FindJobs-Agent

⭐ 251 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**面向求职者的 LLM 岗位分析与 AI 模拟面试工具包**

全栈求职助手：爬取各大科技公司职位，用 LLM 提取要求与技能标签并归入岗位分类，解析 PDF/Word 简历并计算岗位-简历匹配度，基于任意职位描述生成多轮 AI 模拟面试并给出实时反馈。内置 SQLite 持久化、增量爬取与 11 个可插拔职位源适配器。需 Python 3.10+、Node.js 18+、Chrome（Selenium 爬取）及 OpenAI API key；提供 FINDJOBS_DEMO=1 离线演示模式，用确定性 stub LLM 免 key 运行。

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

- 11 个可插拔职位源（腾讯/网易/字节/Amazon/Greenhouse/Lever/美团/Remotive 等）
- LLM 分析职位：技能评分、教育要求抽取、岗位分类
- PDF/Word 简历解析与岗位-简历匹配百分比
- 基于职位描述的多轮 AI 模拟面试与实时反馈

## 适用场景

- 批量抓取并结构化目标公司的招聘职位
- 对照职位找出简历技能缺口
- 投递前用 AI 模拟面试练习
- 在追踪板上管理求职申请状态与跟进日期

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L40: - **Job crawler** — pulls postings from Tencent, NetEase, ByteDance, Amazon and more, via API or Selenium, with aut
> L44: - **AI mock interview** — generates questions from any job description and runs a multi-turn interview with real-ti

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/FindJobs-Agent 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 241 --> 252
    line [243, 242, 243, 244, 245, 250, 251]
```

2026-11-22 243 → 2026-12-21 251（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1027bf4bde0c` · [字段定义](../../DATASET.md)*
