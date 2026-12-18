# he-yufeng/FindJobs-Agent

⭐ 250 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 组织维护 · 中文 README

**求职者的 AI 助手：抓取职位、解析简历并模拟面试**

全栈求职助手，将职位爬取、LLM 分析、简历匹配与模拟面试串联为一条流水线：爬虫从多家公司招聘站点拉取 JD，LLM 提取学历/专业要求、给技能标签打分并归类岗位；简历按 PDF/Word 解析并计算岗位匹配百分比；任意 JD 可驱动多轮 AI 模拟面试并给实时反馈。后端 Python（SQLite 持久化），前端 React。支持 FINDJOBS_DEMO=1 离线演示模式，用确定性 stub LLM 替代付费 API key。爬虫通过可插拔 JobSource 接口扩展，含增量爬取以节省 LLM 预算。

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

- 爬取→LLM 分析→技能差距→模拟面试的完整闭环
- 7 种内置职位源（腾讯/字节/网易/Amazon/Remotive/Greenhouse/Lever 等），经公开 API 无需 key
- Demo 模式离线运行全程，含 54 条样本 JD 与样本简历
- 可插拔 JobSource 接口与增量爬取跳过已处理职位

## 适用场景

- 自动汇总目标公司职位并分析技能要求
- 上传简历得到与 JD 的匹配评分与差距
- 针对某个 JD 进行多轮 AI 模拟面试练习
- 在看板上跟踪投递状态与后续跟进日期

## 场景标签

`网页抓取` `AI 助手` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L12: A full-stack job search assistant that crawls postings from major tech companies, analyzes them with LLMs, parses y
> L34: Four pieces wired into one flow: a crawler pulls postings from company career sites, an LLM reads each one for requ
> L44: - **AI mock interview** — generates questions from any job description and runs a multi-turn interview with real-ti

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/FindJobs-Agent 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 241 --> 251
    line [242, 243, 242, 243, 244, 245, 250]
```

2026-11-19 242 → 2026-12-18 250（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ccaedcd5b3d7` · [字段定义](../../DATASET.md)*
