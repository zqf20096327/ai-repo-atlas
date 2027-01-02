# arielshakaramiro/meetmind.ai

⭐ 66 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/arielshakaramiro/meetmind.ai) · [官网](https://meetmind-ai-ivory.vercel.app) · 个人维护

**面向团队的会议记录 AI 助手：转写并生成摘要与行动项**

Web 应用，接受粘贴转录文本、浏览器录音或上传音频，输出会议摘要、主题、决策、情绪、带负责人/截止时间/优先级的行动项，以及按转录统计的发言时长。后端 FastAPI + Pydantic 校验（失败重试一次），长转录分段分析再合并；AI 调用按 Gemini→Groq→OpenRouter 依次降级。支持英语与印尼语输出，含用户账户、历史检索、管理员角色、审计日志与限流；无 API key 时以固定样例的演示模式运行。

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

- 转录→摘要/决策/行动项的结构化分析，导出 Slack/CSV/.ics/Google Calendar
- Gemini→Groq→OpenRouter 多提供方降级调用链
- 无 API key 的演示模式，界面明确标注样例数据
- 内置 24 条合成印尼语转录的评测集，输出 precision/recall/F1

## 适用场景

- 把会议录音或转录变成带负责人和截止时间的行动项
- 按标题检索并回看历史会议分析结果
- 分析各发言人的说话时长分布

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L34: Paste a transcript, record in the browser or upload audio. You can also ask questions about the meeting and get a s
> L57: FastAPI, Pydantic, SQLite or PostgreSQL, React, Vite and Tailwind CSS, with Gemini, Groq and OpenRouter as AI provi

## 星数曲线

```mermaid
xychart-beta
    title "arielshakaramiro/meetmind.ai 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 64 --> 67
    line [65, 66, 66]
```

2026-12-25 65 → 2027-01-02 66（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `260cdd78848f` · [字段定义](../../DATASET.md)*
