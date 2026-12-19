# he-yufeng/FindJobs-Agent

⭐ 250 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**求职者用的 LLM 求职助手：爬岗位、析技能、模拟面试**

全栈求职助手，四段流水线串联：爬虫从腾讯、字节、网易、Amazon 等公司招聘站抓取职位，LLM 提取学历/专业要求、给技能标签打分并归类到岗位体系；简历解析支持 PDF/Word，与职位计算匹配百分比；可基于任意 JD 生成多轮 AI 模拟面试并给出实时反馈。另有申请状态看板、SQLite 持久化、增量爬取以节省 LLM 预算。FINDJOBS_DEMO=1 可离线跑通全流程，用确定性 stub LLM 替代付费 key，无需 API key。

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

- crawl→LLM 分析→技能差距→模拟面试的一体化流程
- 九类职位源接入：公司爬虫与 Remotive/Greenhouse/Lever/Meituan 等免 key 公共 API
- Demo 模式离线运行，用确定性 stub LLM 不触网络
- 增量爬取维护 seen-ledger，已抓职位跳过 LLM 分析

## 适用场景

- 我投递前想批量分析各大厂 JD 的技能要求并对比自己的简历差距
- 我想针对某个具体职位反复做带实时反馈的多轮模拟面试
- 我想在一个看板里跟踪所有申请状态并设置跟进日期

## 场景标签

`网页抓取` `文档解析` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L41: - **LLM analysis** — extracts education/major requirements, scores skill tags (1–5), and classifies each posting in
> L44: - **AI mock interview** — generates questions from any job description and runs a multi-turn interview with real-ti

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/FindJobs-Agent 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 241 --> 251
    line [242, 243, 242, 243, 244, 245, 250, 250]
```

2026-11-20 242 → 2026-12-19 250（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bfeaccb68e4d` · [字段定义](../../DATASET.md)*
