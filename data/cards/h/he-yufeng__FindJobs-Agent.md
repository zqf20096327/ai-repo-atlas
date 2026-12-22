# he-yufeng/FindJobs-Agent

⭐ 252 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**面向求职者的职位抓取-技能分析-AI 模拟面试全流程工具**

全栈求职助手：抓取腾讯、网易、字节、Amazon 等公司招聘信息，用 LLM 提取学历/专业要求、给技能标签打分并归类职位体系；解析 PDF/Word 简历并与职位计算匹配度；可基于任意职位描述生成多轮 AI 模拟面试并给出实时反馈与报告。前端为 React，后端数据存 SQLite；提供 FINDJOBS_DEMO=1 离线演示模式，用确定性 stub LLM 免 API key 跑通全流程；支持增量抓取与可插拔职位源（freehire、Remotive、Greenhouse、美团、Jobicy 等 11 个内置源）。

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

- 抓取→LLM 分析→简历匹配→模拟面试的一体化流程
- 11 个内置职位源通过统一 JobSource 接口可插拔
- FINDJOBS_DEMO=1 离线演示模式，无需 API key
- 浏览器原生语音合成的语音模拟面试

## 适用场景

- 自动抓取并结构化目标公司的招聘岗位
- 上传简历查看与职位的技能差距和匹配度
- 针对某个 JD 进行带实时反馈的多轮模拟面试
- 在看板上跟踪投递状态与跟进日期

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L41: - **LLM analysis** — extracts education/major requirements, scores skill tags (1–5), and classifies each posting in
> L44: - **AI mock interview** — generates questions from any job description and runs a multi-turn interview with real-ti

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/FindJobs-Agent 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 241 --> 253
    line [243, 242, 243, 244, 245, 250, 251, 252]
```

2026-11-23 243 → 2026-12-22 252（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2a59e0a9df55` · [字段定义](../../DATASET.md)*
