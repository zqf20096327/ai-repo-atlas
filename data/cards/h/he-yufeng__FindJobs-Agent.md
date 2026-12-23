# he-yufeng/FindJobs-Agent

⭐ 252 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**面向求职者的 LLM 求职助手：抓取职位、匹配简历、AI 模拟面试**

全栈求职助手，四条链路串联：爬取腾讯、网易、字节、Amazon 等公司职位（另接入 freehire.me、Remotive、Greenhouse、Lever、美团等 10 种可插拔数据源），用 LLM 提取要求与技能标签并归类岗位体系；解析 PDF/Word 简历并计算岗位-简历匹配百分比与技能缺口；基于任意职位描述生成多轮 AI 模拟面试并给出实时反馈；投递状态看板带跟进日期与时间线历史。支持 FINDJOBS_DEMO=1 离线演示模式（确定性 stub LLM，无需 API key），数据存于本地 SQLite。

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

- 可插拔 JobSource 接口接入 10 种职位数据源，含去重与增量爬取
- LLM 提取学历/专业要求、1–5 分技能评分与岗位分类
- 简历解析与匹配率计算，top_skill_gaps 排名与缺口高亮
- 浏览器原生语音合成/识别的多轮模拟面试，无需额外 key

## 适用场景

- 抓取并结构化目标公司的招聘职位
- 上传简历查看与各职位的技能匹配和缺口
- 针对某个职位描述进行 AI 模拟面试练习
- 在看板上跟踪投递状态与跟进日期

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L40: - **Job crawler** — pulls postings from Tencent, NetEase, ByteDance, Amazon and more, via API or Selenium, with aut
> L45: - **AI mock interview** — generates questions from any job description and runs a multi-turn interview with real-ti

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/FindJobs-Agent 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 241 --> 253
    line [243, 242, 243, 244, 245, 250, 251, 252, 252]
```

2026-11-24 243 → 2026-12-23 252（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `04afbb3585fe` · [字段定义](../../DATASET.md)*
