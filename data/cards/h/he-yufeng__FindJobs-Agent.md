# he-yufeng/FindJobs-Agent

⭐ 253 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**求职者的 LLM 全栈助手：职位爬取、简历匹配与 AI 模拟面试**

全栈求职助手，将四个环节串成一条流程：爬取腾讯、字节、网易、Amazon 等公司招聘页与多个免 key 求职板和远程职位源，LLM 解析职位中的学历、技能与分类，解析 PDF/Word 简历并计算匹配度与技能差距，并可基于任意职位描述发起多轮 AI 模拟面试（含浏览器语音合成/识别）。数据持久化于 SQLite，提供 React 前端、REST API、CSV/ics 导入导出，以及无 API key 的离线 demo 模式（确定性 stub LLM + 56 条内置样例职位）。需 Python 3.10+、Node.js 18+，Selenium 爬虫需 Chrome。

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

- crawl→LLM 分析→简历匹配→模拟面试的一体化流水线，支持增量爬取
- 多轮 AI 模拟面试，实时评分反馈，会话持久化并可续答
- 离线 demo 模式：确定性 stub LLM + 56 条内置样例职位，无需 API key
- 浏览器原生语音合成与识别的语音面试，无需额外密钥

## 适用场景

- 批量爬取目标公司的职位并让 AI 提炼技能要求
- 上传简历查看与各职位的匹配度和技能差距排名
- 针对某个 JD 进行带反馈的多轮模拟面试
- 用看板跟踪投递状态、跟进日期并导出 CSV/日历

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L41: - **LLM analysis** — extracts education/major requirements, scores skill tags (1–5), and classifies each posting in
> L45: - **AI mock interview** — generates questions from any job description and runs a multi-turn interview with real-ti

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/FindJobs-Agent 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-28", "2026-12-30"]
    y-axis "stars" 241 --> 254
    line [243, 242, 243, 244, 245, 250, 251, 252, 253, 253]
```

2026-12-01 243 → 2026-12-30 253（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f62fc467eba3` · [字段定义](../../DATASET.md)*
