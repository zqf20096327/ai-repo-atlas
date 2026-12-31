# brockamer/findajob

⭐ 21 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/brockamer/findajob) · 个人维护

**自托管求职助手：夜间筛选职位并生成定制申请材料**

在自己机器上运行的求职流水线：夜间拉取 LinkedIn、公司官网（Greenhouse/Ashby/Lever）、Gmail 求职邮件等来源的职位，按用户背景对每个职位打 1-10 分；用户选定职位后生成公司简报、定制简历、求职信与联系人推介。通过 60-90 分钟的设置访谈构建用户画像，每周可建议用户审批的过滤规则，并以 Web UI 跟踪申请进度。所有 AI 调用经 OpenRouter 计费，支持免费模型模式（每日限额）；以单个 Docker 容器部署，数据存于本地 state/ 目录。README 标明项目处于活跃开发期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 夜间定时抓取多来源职位并按用户画像打分排序
- 为选定职位生成公司简报、定制简历、求职信与人脉推介
- 60-90 分钟设置访谈自动构建用户画像与搜索配置
- 可建议按用户拒绝原因生成的过滤规则，审批后生效

## 适用场景

- 每晚自动筛选新职位，只看值得投递的高分匹配
- 为特定职位生成定制简历和求职信
- 从匹配到面试、offer 的求职进度跟踪

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5: findajob is a job-search assistant that you run on your own machine. Each night it reads new job listings and gives 
> L89: - **Finds and scores jobs each night.** findajob reads listings from the sources you turn on. It gives each job a s
> L115: findajob runs as one Docker container: Python 3.12, FastAPI and HTMX for the web app, SQLite for the data, and a s

## 星数曲线

```mermaid
xychart-beta
    title "brockamer/findajob 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-27", "2026-12-31"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-02 20 → 2026-12-31 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `10a2229811b9` · [字段定义](../../DATASET.md)*
