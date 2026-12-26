# coderzc/open-xiaoai-bridge

⭐ 523 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/coderzc/open-xiaoai-bridge) · 个人维护 · 中文 README

**让小爱音箱接入多种外部 AI 服务的桥接器**

以服务端形式运行，将小爱音箱的语音输入转发给小智 AI、OpenClaw、OpenAI 兼容服务、QwenPaw、T3 Code 等后端，并把回复经 TTS 播报回音箱。支持自定义唤醒词路由到不同后端或 Agent、多轮连续对话、VAD+KWS 前置检测、本地 SherpaASR 或接管小爱原生 ASR 两种识别模式，并提供 HTTP API 远程播放文字/音频与控制音箱。使用前需先给音箱刷机开启 SSH 并安装 Rust Client；提供 Docker Compose 与本地编译两种部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义唤醒词路由到不同 AI 服务或不同 OpenClaw Agent
- 连续对话支持 local_asr（本地 VAD+SherpaASR）与 xiaoai_asr 两种模式
- TTS provider 可选小爱原生、豆包、OpenAI 兼容服务或 MLX-Audio
- HTTP API 支持播放文字/音频、唤醒、打断与状态查询

## 适用场景

- 把家里的小爱音箱改造成接入自有 AI Agent 的语音终端
- 不同唤醒词分别调用不同 AI 助手完成查询或任务
- 通过 HTTP API 远程控制音箱播放通知内容

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: **小爱音箱与外部 AI 服务（小智 AI、OpenClaw、OpenAI 兼容服务、QwenPaw、T3 Code）的桥接器**
> L9: 打破小爱音箱的封闭生态，灵活接入多种 AI 服务，提供 HTTP API 实现远程控制。
> L24: |🦞 **OpenClaw 集成**|接入 OpenClaw，支持连续对话，可选豆包 TTS 或小爱原生 TTS|

## 星数曲线

```mermaid
xychart-beta
    title "coderzc/open-xiaoai-bridge 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 477 --> 527
    line [481, 482, 484, 486, 490, 489, 492, 494, 499, 502, 504, 505, 509, 512, 513, 514, 515, 519, 520, 521, 522, 523]
```

2026-11-27 481 → 2026-12-26 523（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `de1665ddf12d` · [字段定义](../../DATASET.md)*
