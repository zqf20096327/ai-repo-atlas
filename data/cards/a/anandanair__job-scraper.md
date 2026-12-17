# anandanair/job-scraper

⭐ 52 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/anandanair/job-scraper) · 个人维护

**自托管求职工具：抓取职位、AI 改写简历并生成 ATS PDF**

以 Next.js/TypeScript 编写的自托管求职工作流应用：通过原生 Chrome TLS 模拟抓取 LinkedIn、Greenhouse、Lever、Ashby、RemoteOK 等来源的职位，用 LLM 做职位评分与三阶段简历改写（策略提取、XYZ 句式撰写、时间线校验），并由 PDFKit 生成 ATS 排版简历；另含求职信、招聘者触达、面试准备等 Copilot 与公司情报聚合。依赖 Supabase 作数据库，可用本地调度器或 GitHub Actions 定时执行。每日每平台 30 条抓取上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多来源纯 TypeScript 抓取（LinkedIn 访客端点、Greenhouse/Lever/Ashby 公共看板、RemoteOK、CareersFuture）
- 三阶段反幻觉简历改写流水线，附时间线完整性校验与 PDFKit 内存编译 ATS PDF
- 统一 LLM 网关：Gemini、OpenAI、Anthropic、Fireworks 及 OpenAI 兼容端点（含 Ollama 本地模式）
- 本地后台调度（Task Scheduler/LaunchAgent/cron）或 GitHub Actions 云端定时工作流

## 适用场景

- 自动定时抓取并按我的简历给职位打分排序
- 针对具体职位生成改写简历、求职信与面试准备材料
- 在决定投递前聚合查看公司口碑与风险情报
- 用本地 Ollama 端点跑完整流程而不付云端 API 费用

## 场景标签

`网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Self-hosted, 100% TypeScript job discovery, grounded company intelligence, 3-stage AI resume tailoring, and 1:1 A
> L28: - **Bring Your Own AI — Cloud or 100% Local** — Official SDK gateway for **Google Gemini**, **OpenAI** (Responses A
> L83: ### 📄 3-Stage Agentic Resume Tailoring & 1:1 ATS PDF Engine

## 星数曲线

```mermaid
xychart-beta
    title "anandanair/job-scraper 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-16", "2026-12-17"]
    y-axis "stars" 50 --> 53
    line [52, 51, 52, 52]
```

2026-12-03 52 → 2026-12-17 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `81a42e732de5` · [字段定义](../../DATASET.md)*
