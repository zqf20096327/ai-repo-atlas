# saeedkolivand/ai-job-hunter-app

⭐ 69 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/saeedkolivand/ai-job-hunter-app) · [官网](https://aijobhunter.app) · 个人维护

**本地优先 AI 桌面求职助手：抓职位、匹配简历、生成文书**

基于 Tauri/Rust 与 React 的桌面应用，抓取招聘网站职位，将职位与用户简历匹配并给出 ATS 评分与技能差距分析，流式生成简历与求职信并导出 DOCX/PDF/TXT。AI 供给侧支持 Ollama 全离线运行、自带 API key 或经由 CLI agent（Claude Code、Codex、Gemini CLI）路由。数据存储在本机 SQLite 与系统钥匙串，无应用后端；Rust 层强制证据溯源，关键判定为确定性规则而非模型意见，含编造审查门。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 职位抓取、简历匹配、ATS 评分与技能差距分析
- 流式生成简历/求职信，DOCX/PDF/TXT 导出
- 支持 Ollama 全离线或自带 API key，可路由到 CLI agent
- Rust 层强制证据溯源与编造审查门，数据本地存储

## 适用场景

- 自动收集招聘网站职位并筛选与自身简历匹配的岗位
- 离线生成针对具体职位的简历和求职信
- 追踪所有已投递申请并定时执行职位搜索

## 场景标签

`网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Your local-first, AI-native desktop assistant for job searching, résumé &amp; cover-letter generation, and assisted
> L27: - **Résumé & cover-letter generation**: streaming generation with your AI provider, DOCX / PDF / TXT export, ATS-sa
> L31: - **Bring your own AI**: Ollama (fully offline), OpenAI, Anthropic, Gemini, OpenAI-compatible servers, or CLI agent

## 星数曲线

```mermaid
xychart-beta
    title "saeedkolivand/ai-job-hunter-app 星数(近 7 点)"
    x-axis ["2026-11-16", "2026-11-26", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 63 --> 70
    line [64, 65, 66, 67, 68, 69, 69]
```

2026-11-16 64 → 2026-12-15 69（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5480d3ca8a57` · [字段定义](../../DATASET.md)*
