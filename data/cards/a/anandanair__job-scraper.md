# anandanair/job-scraper

⭐ 54 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/anandanair/job-scraper) · 个人维护

**自托管求职工具：抓取职位、AI 改写简历并生成 ATS PDF**

基于 Next.js/TypeScript/Supabase 的自托管求职工作流工具：从 LinkedIn、Greenhouse、Lever、Ashby、RemoteOK 等来源抓取职位，三阶段流水线按目标岗位改写简历要点并做时间线校验，用 PDFKit 在内存中排版 1:1 ATS PDF，附带公司情报聚合、求职信、面试准备与申请追踪。依赖 Supabase 账号与 AI API key，抓取侧设每日 30 条硬上限。提供 Windows/macOS 桌面安装包、Portable ZIP、终端脚本安装及 Vercel 云部署。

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

- 多来源纯 TypeScript 抓取（impit TLS 模拟 + cheerio 解析），每平台每日 30 条硬上限
- 三阶段简历改写：策略提取、XYZ 公式改写、确定性校验器做时间线完整性与页数校验
- 统一 SDK 网关接入 Gemini、OpenAI、Anthropic、Fireworks 及 OpenAI 兼容端点（含本地 Ollama）
- 提供桌面安装包（.exe/.dmg）、Portable ZIP、一键安装脚本与 Vercel 云部署多种运行方式

## 适用场景

- 聚合多个招聘来源的职位并按 ATS 匹配度排序
- 针对具体岗位生成定制简历 PDF、求职信与面试准备材料
- 追踪投递状态并设置跟进提醒
- 在本地通过 Ollama 端点离线完成简历改写

## 场景标签

`网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Self-hosted, 100% TypeScript job discovery, daily apply workflow, grounded company intelligence, 3-stage AI resum
> L29: - **Bring Your Own AI — Cloud or 100% Local** — Official SDK gateway for **Google Gemini**, **OpenAI** (Responses A

## 星数曲线

```mermaid
xychart-beta
    title "anandanair/job-scraper 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 50 --> 55
    line [52, 51, 52, 53, 54, 54]
```

2026-12-03 52 → 2026-12-20 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `272c124a4bcb` · [字段定义](../../DATASET.md)*
