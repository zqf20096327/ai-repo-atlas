# he-yufeng/FindJobs-Agent

⭐ 252 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**面向求职者的 LLM 求职工具：职位抓取、简历评分与 AI 模拟面试**

全栈求职助手，四段流水线串联：爬虫从腾讯、网易、字节、Amazon 等公司招聘站抓取职位，LLM 提取学历/专业要求并给技能标签打分（1–5）、归类到岗位分类体系；简历解析后与职位计算匹配百分比并输出技能缺口排名；任意职位描述可驱动多轮 AI 模拟面试并生成反馈。内置 8 种数据源（含 freehire/Remotive/Greenhouse/Lever 等免 key API）、SQLite 持久化、增量爬取与应用追踪看板（CSV/ICS 导入导出）。设置 FINDJOBS_DEMO=1 可离线以确定性 stub LLM 跑通全流程，无需 API key。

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

- 爬取→LLM 分析→简历匹配→模拟面试一条流水线，可单阶段运行
- 8 个可插拔职位源（JobSource 接口），多数走免 key 公开 API
- FINDJOBS_DEMO=1 离线演示模式，内置 56 条样例职位与样例简历
- 浏览器原生语音合成/识别的语音面试，无需额外 key 或后端

## 适用场景

- 抓取目标公司职位并生成结构化技能要求与分类
- 上传简历查看与各职位的匹配度和技能缺口
- 针对某个职位描述进行多轮 AI 模拟面试并获得反馈
- 在应用追踪看板中记录投递状态与跟进日期

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L34: Four pieces wired into one flow: a crawler pulls postings from company career sites, an LLM reads each one for requ
> L41: - **LLM analysis** — extracts education/major requirements, scores skill tags (1–5), and classifies each posting in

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d4d05406184d` · [字段定义](../../DATASET.md)*
