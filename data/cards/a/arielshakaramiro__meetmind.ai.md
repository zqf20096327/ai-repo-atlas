# arielshakaramiro/meetmind.ai

⭐ 66 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/arielshakaramiro/meetmind.ai) · [官网](https://meetmind-ai-ivory.vercel.app) · 个人维护

**把会议录音或转写文本整理成摘要、决定与行动项的助手**

FastAPI + React 的会议分析应用：粘贴转写文本、浏览器录音或上传音频，生成摘要、主题、决定、行动项（含负责人/期限/优先级）与发言人发言时长统计，可导出 Slack、CSV、.ics、Google Calendar，并支持对会议内容提问的流式回答。AI 输出经 Pydantic 模式校验（一次重试），长转写分段分析后合并；Gemini、Groq、OpenRouter 依次回退。无 AI key 时运行演示模式，仅输出固定样例。界面与 AI 输出支持英文与印尼语。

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

- 摘要、决定、行动项（负责人/期限/优先级）与发言人发言时长统计
- Gemini→Groq→OpenRouter 的回退链与 Pydantic 输出校验
- 导出 Slack、CSV、.ics、Google Calendar；分析历史可搜索
- 无 AI key 时自动进入演示模式，界面明确标注样例数据

## 适用场景

- 会后从录音或转写快速得到摘要与行动项
- 把行动项导出到 Slack 或日历跟踪执行
- 核对每位发言人的发言时长

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L34: Paste a transcript, record in the browser or upload audio. You can also ask questions about the meeting and get a s
> L49: Model output is validated against Pydantic schemas, with one retry. Long transcripts are split, analyzed in parts, 

## 星数曲线

```mermaid
xychart-beta
    title "arielshakaramiro/meetmind.ai 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-28"]
    y-axis "stars" 64 --> 67
    line [65, 66]
```

2026-12-25 65 → 2026-12-28 66（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `db8c70f49f46` · [字段定义](../../DATASET.md)*
