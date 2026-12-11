# koteshrv/career-agent

⭐ 28 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/koteshrv/career-agent) · [官网](https://careeragent.fyi) · 个人维护

**自托管求职助手：抓取职位、按简历排序、生成定制简历**

CareerAgent 是一个可自托管的求职工具链：抓取用户选择的公司招聘站职位（约 240 个 ATS/招聘站适配器）、根据简历对职位打分排序、生成定制简历与求职信，并通过 Chrome 扩展自动填写申请表供用户审核提交。一条 docker compose 命令在本机运行，数据留在本地，AI 通过 API key、本地模型或已有 AI CLI 订阅接入。技术栈为 Node/Fastify/Postgres(pgvector)/Redis/React/Python。同代码也运行托管版 careeragent.fyi。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抓取 36,000 个公司招聘页并与简历进行匹配排序
- 生成定制简历与求职信，Chrome 扩展自动填写申请表
- 自托管部署，支持 API key、本地模型或 AI CLI 订阅三种 AI 接入方式
- Telegram 职位提醒与申请流程跟踪

## 适用场景

- 在自己选择的公司招聘站上批量查找匹配简历的职位
- 为具体职位生成定制简历和求职信
- 自动填写申请表后人工审核提交
- 本地保存求职数据并接收新职位提醒

## 场景标签

`网页抓取` `AI 写作` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Find jobs on the company career sites you choose, rank them against your resume, draft tailored resumes and
> L19: This repo is the whole product, and it runs on your own computer with one `docker compose up`: your data stays on y
> L20: machine and the AI is your own (an API key, a local model, or the AI CLI subscription you already have). The same c

## 星数曲线

```mermaid
xychart-beta
    title "koteshrv/career-agent 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 4 --> 30
    line [6, 17, 23, 26, 27, 28, 28]
```

2026-12-02 6 → 2026-12-11 28（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ef7eb875b142` · [字段定义](../../DATASET.md)*
