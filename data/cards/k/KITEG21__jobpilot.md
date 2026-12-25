# KITEG21/jobpilot

⭐ 17 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/KITEG21/jobpilot) · 个人维护 · 中文 README

**自托管求职驾驶舱：抓取职位、AI 评分并生成定制简历求职信**

自托管的求职流程管理应用，含 React+Vite 前端与 FastAPI 后端。按计划运行已保存的搜索，调用门户 CLI 与 no-code 来源抓取职位；用低成本模型对职位去重并按用户档案打分；为每个职位生成匹配分析、定制简历 PDF 与求职信；通过可见 Chrome 浏览器代理填表，提交前默认停下待确认。所有状态记录在 CSV tracker 中，以漏斗与看板展示，数据存于本地 workspace/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定时抓取职位并去重、按用户档案 0–100 打分
- 为每个职位生成匹配分析、定制简历与求职信
- 可见 Chrome 浏览器代理辅助/自动填表，提交前默认需人工确认
- 漏斗与看板跟踪每份申请状态，支持导入导出备份

## 适用场景

- 定时抓取多个招聘门户的新职位并自动筛选排序
- 针对每个职位生成定制简历和求职信
- 用浏览器代理半自动填写申请表并跟踪投递结果
- 审计并优化自己的简历、LinkedIn、GitHub 主页

## 场景标签

`网页抓取` `AI 写作` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A self-contained job-search cockpit: a UI, several AI providers, saved and scheduled searches per
> L19: JobPilot automates the repetitive parts of a job search and keeps you in control of the decisions:
> L24: - **Prepare**: a canonical profile generates the master CV; each posting gets a fit analysis, a tailored CV and a c

## 星数曲线

```mermaid
xychart-beta
    title "KITEG21/jobpilot 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 7 --> 18
    line [8, 13, 15, 16, 17, 17]
```

2026-12-14 8 → 2026-12-25 17（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4e15d9f37854` · [字段定义](../../DATASET.md)*
