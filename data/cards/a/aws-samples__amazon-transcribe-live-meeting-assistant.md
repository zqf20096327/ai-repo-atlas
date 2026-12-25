# aws-samples/amazon-transcribe-live-meeting-assistant

⭐ 179 · Python · MIT-0 · 推送 2026-12-24 · [GitHub](https://github.com/aws-samples/amazon-transcribe-live-meeting-assistant) · [官网](https://aws-samples.github.io/amazon-transcribe-live-meeting-assistant/) · 组织维护

**加入线上会议的 AI 助手：实时转录、翻译、问答与纪要**

AWS 官方示例方案（MIT-0），部署到用户自己的 AWS 账户。虚拟参会者加入 Zoom/Teams/Google Meet/Webex/Chime 会议，经 Amazon Transcribe 或按需 ASR 微虚机生成带说话人标注的实时转录与 75+ 语言翻译；会议中可向助手提问、快速生成摘要与行动项、检索共享屏幕幻灯片；含会议同意记录、保留策略、逐会议成本估算。通过 CloudFormation 快速部署，约 35–40 分钟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时转录并区分共享会议室麦克风的多位说话人，75+ 语言实时翻译
- 带工具的会议助手 Agent，可搜索本次/历史会议、文档与网络
- 双向 MCP：可挂载外部 MCP 服务器工具，自身亦是 MCP 服务器
- 会议同意记录与保留策略、逐会议成本明细

## 适用场景

- 让 AI 参会者在 Zoom/Teams 会议中做实时转录与翻译
- 会中即时提问并会后获取摘要与行动项
- 需要合规记录参会者同意的会议录制场景

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: **An AI teammate in your meetings, not just a note taker.** LMA joins your Zoom, Microsoft Teams, Google Meet, Webex
> L63: Audio streams over a secure WebSocket to the transcriber service on AWS Fargate. That service sends it to the meeti

## 星数曲线

```mermaid
xychart-beta
    title "aws-samples/amazon-transcribe-live-meeting-assistant 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-10", "2026-12-24", "2026-12-25"]
    y-axis "stars" 171 --> 180
    line [172, 173, 174, 175, 177, 178, 179]
```

2026-11-26 172 → 2026-12-25 179（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b8a8104bdacd` · [字段定义](../../DATASET.md)*
