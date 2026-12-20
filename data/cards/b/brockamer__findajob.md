# brockamer/findajob

⭐ 20 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/brockamer/findajob) · 个人维护

**自托管求职流水线：筛职位并生成定制申请材料**

在自己机器上运行的求职助手：每晚读取来自 LinkedIn（RapidAPI）、Indeed、Greenhouse/Ashby/Lever 招聘页、Gmail 求职邮件及手动粘贴的职位，按用户背景打 1–10 分，默认展示 7 分以上职位；对选定职位生成公司简报、定制简历、求职信、内推消息与面试准备。固定规则先行过滤不匹配职位以减少 AI 调用。单容器部署（Python 3.12/FastAPI/HTMX/SQLite），Web UI 分诊，AI 调用统一经 OpenRouter，可设月度消费上限与免费模式。项目标注处于活跃开发期，升级前需读 CHANGELOG。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每晚自动抓取多来源职位并按背景 1–10 分打分
- 生成定制简历、求职信、公司简报、内推消息与面试准备
- 从固定规则到可审批的学习规则的渐进过滤机制
- Docker Compose 单容器部署，个人数据留在本地 state/ 目录

## 适用场景

- 自动筛选每晚新增的职位并只看值得投递的
- 为看中的职位一键生成定制简历与求职信
- 跟踪每份申请从匹配到 offer 的进展与拒信
- 控制 AI 消耗预算或使用免费模式降低成本

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5: findajob is a job-search assistant that you run on your own machine. Each night it reads new job listings and gives 
> L89: - **Finds and scores jobs each night.** findajob reads listings from the sources you turn on. It gives each job a s
> L115: findajob runs as one Docker container: Python 3.12, FastAPI and HTMX for the web app, SQLite for the data, and a s

## 星数曲线

```mermaid
xychart-beta
    title "brockamer/findajob 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-21 20 → 2026-12-20 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bdd5a56f3c95` · [字段定义](../../DATASET.md)*
