# ahab8055/AutoApply

⭐ 3 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/ahab8055/AutoApply) · 个人维护

**自托管 AI 求职平台：找岗、匹配打分、定制简历并自动投递**

开源可自托管的求职与自动投递平台：从 Greenhouse、Lever、Ashby 职位板及 HN Who is hiring 抓取职位，用 LLM 按用户画像打分匹配，逐岗定制简历（不虚构内容），通过 Chrome 扩展在用户浏览器中填写并提交申请表。内置审核队列处理不确定项，默认保守策略（每日上限 15 份申请、未知项入队、自动提交默认关闭）。技术栈为 NestJS、Next.js、Postgres、pg-boss 队列与 MV3 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 Greenhouse/Lever/Ashby 职位板与 HN Who is hiring 招聘帖
- LLM 按画像打分匹配并逐岗定制简历，不虚构事实
- Chrome 扩展在本地浏览器填写并提交申请表单
- 审核队列与每日投递硬上限等保守默认设置

## 适用场景

- 批量收集多个招聘平台的职位并按匹配度排序
- 针对每个职位自动生成定制版简历
- 让浏览器扩展代填申请表，人工审核后提交

## 场景标签

`浏览器自动化` `网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L6: Open-source, self-hosted job search + auto-apply platform. It finds jobs (Greenhouse, Lever, Ashby boards, HN "Who i
> L8: **Stack:** NestJS · Next.js · Postgres (Drizzle) · pg-boss · Chrome extension (MV3) · LLMs via Gemini / Groq / local

## 星数曲线

```mermaid
xychart-beta
    title "ahab8055/AutoApply 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `8b6e41b8c5bf` · [字段定义](../../DATASET.md)*
