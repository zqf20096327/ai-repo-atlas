# anandanair/job-scraper

⭐ 51 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/anandanair/job-scraper) · 个人维护

**自托管求职工具：抓取职位并生成定制 ATS 简历**

自托管的求职工作流应用，用 Next.js/TypeScript/Supabase 构建：从 LinkedIn、Greenhouse、Lever、Ashby、RemoteOK 等来源抓取职位，对职位打分，经 3 阶段流水线改写简历要点并生成 ATS PDF，附带求职信、招聘者触达文案与面试准备等按需生成功能。LLM 接入通过 SDK 网关支持多家云服务及 OpenAI 兼容本地端点，GitHub Actions 提供定时抓取与评分工作流，本地提供安装脚本与桌面快捷方式。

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

- 纯 TypeScript 抓取器：impit TLS 模拟 + cheerio 解析，覆盖 LinkedIn/Greenhouse/Lever/Ashby/RemoteOK
- 3 阶段简历定制流水线（Strategist/Copywriter/Validator）与 PDFKit 内存生成 ATS PDF
- 统一 SDK LLM 网关：Gemini/OpenAI/Anthropic/Fireworks 及 OpenAI 兼容端点，带 RPM 限速与预算估算
- GitHub Actions 定时工作流：抓取、评分、简历定制、过期清理

## 适用场景

- 自动从多个招聘平台抓取并筛选匹配我简历的职位
- 针对具体职位定制简历并导出 ATS 格式 PDF
- 生成求职信、招聘者触达文案和面试准备材料
- 在求职过程中追踪申请状态与面试时间线

## 场景标签

`AI 写作` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Self-hosted, 100% TypeScript job discovery, grounded company intelligence, 3-stage AI resume tailoring, and 1:1 A
> L28: - **Bring Your Own AI — Cloud or 100% Local** — Official SDK gateway for **Google Gemini**, **OpenAI** (Responses A
> L83: ### 📄 3-Stage Agentic Resume Tailoring & 1:1 ATS PDF Engine

## 星数曲线

```mermaid
xychart-beta
    title "anandanair/job-scraper 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 50 --> 53
    line [52, 51, 51]
```

2026-12-03 52 → 2026-12-07 51（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e78b7091c067` · [字段定义](../../DATASET.md)*
