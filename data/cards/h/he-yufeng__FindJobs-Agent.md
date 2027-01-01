# he-yufeng/FindJobs-Agent

⭐ 255 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**面向求职者的 LLM 职位分析与 AI 模拟面试工具**

全栈求职助手：爬取多家公司招聘页职位，用 LLM 提取要求与技能标签并归类职位体系；解析 PDF/Word 简历并计算职位-简历匹配度与技能缺口；可基于职位描述运行多轮 AI 模拟面试并生成反馈报告；附带投递状态看板、CSV/iCal 导入导出与浏览器语音朗读/识别。提供离线 Demo 模式（确定性 stub LLM、SQLite 示例数据），无需 API key 即可跑通全流程；正式使用需 OpenAI 兼容 key。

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

- 爬取腾讯、网易、字节、Amazon 等来源并做清洗去重与增量爬取
- 简历解析、技能评分与职位匹配缺口（top_skill_gaps）输出
- 基于职位描述的多轮 AI 模拟面试，含实时反馈与历史记录
- 离线 Demo 模式：内置 56 条样例职位与确定性 stub LLM

## 适用场景

- 批量抓取目标公司职位并分析技能要求
- 上传简历查看与各职位的匹配度与技能缺口
- 针对某个 JD 进行多轮模拟面试并获得评分反馈
- 用看板跟踪投递状态与跟进日期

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
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 241 --> 256
    line [243, 242, 243, 244, 245, 250, 251, 252, 253, 255, 255]
```

2026-12-03 243 → 2027-01-01 255（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4364efbab966` · [字段定义](../../DATASET.md)*
