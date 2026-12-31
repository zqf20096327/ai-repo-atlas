# aws-samples/amazon-transcribe-live-call-analytics

⭐ 134 · JavaScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/aws-samples/amazon-transcribe-live-call-analytics) · 组织维护

**呼叫中心实时通话转录、分析与坐席辅助的 AWS 示例方案**

基于 AWS 服务的端到端呼叫中心分析示例方案：通过 Amazon Chime SDK Voice Connector（SIPREC/NBR）、Genesys AudioHook、Amazon Connect 等多种接入方式摄取通话音频，实时流式送入 Amazon Transcribe 生成双声道转录，经 Lambda 处理后写入 DynamoDB 并通过 AppSync 向 Web 界面推送实时事件。可选功能包括基于 QnABot（Amazon Lex + Bedrock）的坐席辅助与通话结束后的转录摘要，Web UI 经 Cognito 认证，支持 Amazon Translate 翻译转录文本。部署方式为 AWS CloudFormation 一键堆栈，可先以演示模式的 Asterisk PBX 试用，再接入现有呼叫中心。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种通话音频摄取通道：SIPREC、NBR、Genesys AudioHook、Amazon Connect、WebSocket
- 基于 Amazon Transcribe 实时通话转录，端到端延迟通常数秒
- 可选坐席辅助（Amazon Lex + Bedrock/QnABot）与通话摘要
- CloudFormation 模板部署，内置演示 Asterisk PBX 模式

## 适用场景

- 为现有呼叫中心接入实时通话转录与质量监控
- 给坐席提供通话中的实时辅助信息，减少人工笔记
- 通话结束后自动生成摘要供复盘

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L20: Our sample solution, Live Call Analytics with Agent Assist (LCA), does most of the heavy lifting associated with pr
> L39: When a new caller or agent Kinesis Video stream is initiated, an event is fired using EventBridge. This event trigg
> L43: Another Lambda function, the Call Event Processor, fed by Kinesis Data Streams, processes and enriches call metadat

## 星数曲线

```mermaid
xychart-beta
    title "aws-samples/amazon-transcribe-live-call-analytics 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 133 --> 135
    line [134, 134]
```

2026-12-30 134 → 2026-12-31 134（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c2d4b1ef3d79` · [字段定义](../../DATASET.md)*
