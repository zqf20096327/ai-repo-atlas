# arielshakaramiro/meetmind.ai

⭐ 65 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/arielshakaramiro/meetmind.ai) · [官网](https://meetmind-ai-ivory.vercel.app) · 个人维护

**将会议录音/转写稿转为摘要、决议与行动项的 AI 助手**

FastAPI + React 的 Web 应用：用户在浏览器录音或上传音频文件，经语音转写（带说话人标签）后由 LLM 生成结构化结果——摘要、主题、决议、会议氛围及含负责人/截止时间/优先级的行动项，并支持针对会议内容流式问答与导出到 Slack、CSV、日历。采用 Gemini→Groq→OpenRouter 的多供应商降级调用链，模型输出经 Pydantic 校验，长转写分段分析后合并。无 API key 时以固定样例的 demo 模式运行。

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

- Gemini→Groq→OpenRouter 三级 provider 降级调用链
- 浏览器录音或上传音频，转写带说话人标签并统计发言时长
- 行动项可导出到 Slack、CSV、.ics、Google Calendar
- 内置 24 条合成印尼语转写稿的评估集，报告 precision/recall/F1

## 适用场景

- 开会后上传录音，自动生成摘要与行动项清单
- 把行动项同步到 Slack 或 Google Calendar 跟进
- 向 AI 提问回溯会议中的具体决定

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Turn a meeting transcript or recording into a summary, decisions, and action items.**
> L24: - **Provider fallback**: Gemini, then Groq, then OpenRouter
> L40:     UI[React + Vite] -- /api --> API[FastAPI]

## 星数曲线

```mermaid
xychart-beta
    title "arielshakaramiro/meetmind.ai 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 64 --> 66
    line [65, 65]
```

2026-12-25 65 → 2026-12-26 65（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f89c15ece5c1` · [字段定义](../../DATASET.md)*
