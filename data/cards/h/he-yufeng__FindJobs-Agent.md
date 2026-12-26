# he-yufeng/FindJobs-Agent

⭐ 252 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**面向求职者的 LLM 求职助手：爬岗位、析技能、AI 模拟面试**

全栈求职助手，串联爬取→LLM 分析→简历匹配→模拟面试四步：爬虫从腾讯、网易、字节、Amazon 等公司招聘站抓取职位，LLM 提取学历/专业要求、给技能标签打分并归类职位体系；解析 PDF/Word 简历并计算岗位匹配百分比，可基于任意职位描述生成多轮 AI 模拟面试并给出实时反馈。含 React 前端、SQLite 持久化、申请追踪看板（CSV/ics 导入导出）。无 API key 时可跑离线 demo 模式，全部 LLM 调用经确定性 stub 且不触网。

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

- 爬取→LLM 分析→技能缺口→模拟面试的全流程，一次终端命令可离线复现（56 条样例职位）
- PDF/Word 简历解析与岗位匹配打分，输出 matched/missing 技能及 top-10 缺口
- 基于职位描述的多轮 AI 模拟面试，支持浏览器语音合成与语音识别
- 六种可插拔职位来源（公司爬虫、freehire.me、Remotive、Greenhouse、Lever、SmartRecruiters），经统一 JobSource 接口注册

## 适用场景

- 批量抓取并结构化大厂职位，筛出与我简历匹配度高的岗位
- 面试前针对某个 JD 做多轮 AI 模拟面试并拿到反馈报告
- 用看板追踪投递状态、跟进日期并导出 CSV/日历

## 场景标签

`网页抓取` `文档解析` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L41: - **LLM analysis** — extracts education/major requirements, scores skill tags (1–5), and classifies each posting in
> L45: - **AI mock interview** — generates questions from any job description and runs a multi-turn interview with real-ti

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/FindJobs-Agent 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 241 --> 253
    line [243, 242, 243, 244, 245, 250, 251, 252, 252]
```

2026-11-27 243 → 2026-12-26 252（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e5cfb1a83826` · [字段定义](../../DATASET.md)*
