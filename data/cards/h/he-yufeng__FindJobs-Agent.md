# he-yufeng/FindJobs-Agent

⭐ 252 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/he-yufeng/FindJobs-Agent) · 个人维护 · 中文 README

**求职全流程助手：爬取职位、LLM 分析、简历匹配与 AI 模拟面试**

全栈求职工具：爬虫从腾讯、网易、字节、Amazon 等公司招聘站抓取职位（另带 freehire.me、Remotive、Greenhouse、Lever、SmartRecruiters 等可选源），LLM 提取学历/专业要求并给技能打分归类；解析 PDF/Word 简历并计算岗位匹配度与技能缺口；可基于任意职位描述生成多轮 AI 模拟面试并给出反馈，支持浏览器语音合成与识别。数据存 SQLite，提供投递跟踪看板与 CSV/iCal 导出。无 API key 时可用离线 demo 模式（确定性 stub LLM）。后端 Python 包，前端 React。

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

- 爬取→LLM 分析→简历匹配→模拟面试的完整流水线
- 离线 demo 模式：56 条内置样例职位 + 确定性 stub LLM，无需 API key
- 简历解析（PDF/Word）与岗位-简历匹配度、技能缺口排名
- 基于职位描述的多轮 AI 模拟面试，含浏览器语音朗读与语音输入

## 适用场景

- 批量抓取并结构化大厂招聘信息，筛选匹配岗位
- 上传简历查看与目标职位的技能缺口
- 求职前针对具体 JD 进行带反馈的模拟面试
- 用看板跟踪投递状态与跟进日期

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
    x-axis ["2026-11-26", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 241 --> 253
    line [243, 242, 243, 244, 245, 250, 251, 252, 252]
```

2026-11-26 243 → 2026-12-25 252（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3171586111a3` · [字段定义](../../DATASET.md)*
