# yuzen9622/mm2t

⭐ 26 · Swift · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/yuzen9622/mm2t) · [官网](https://mm2t.yuzen.dev/en) · 个人维护 · 中文 README

**macOS 菜单栏会议录音器：本地说话人识别与 AI 会议纪要**

运行于 macOS 菜单栏的会议录音应用，无机器人加入会议、不录屏，支持 Google Meet、Teams、Zoom、Webex 的会议检测与自动起停录制。在线会议将麦克风与远端音频分轨保存，说话人识别在本机运行，可保存声纹复用。转录后生成逐字稿、清洗稿、按人要点与含时间戳的摘要四种视图，支持 Markdown 编辑与导出 docx。各环节可选用本地模型、订阅云服务或自备 API key；另提供可 Docker 部署的自托管转录服务器（faster-whisper + Breeze-ASR-25）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地说话人识别与声纹保存，录音存储在本机
- 转录后生成四种视图：逐字稿/清洗稿/按人要点/含时间戳摘要
- 本地模型、mm2t 云计划、自备 key、自托管服务器四种服务来源可选
- 自托管转录服务器基于 faster-whisper，提供 Docker 镜像

## 适用场景

- 录制线上会议并在会后获得带说话人标签的逐字稿
- 自动生成含决策与行动项的会议摘要
- 向 AI 助手询问过往会议决定并跳转到引用原文
- 用自有 GPU 机器自托管转录服务避免按量付费

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14:  A meeting recorder that lives in your Mac's menu bar. Follow live captions during a meeting and review a speaker-l
> L45: Once transcription finishes, you can read the transcript. Configure a summary model to generate the other three vie
> L106: |Post-meeting transcription and live captions|ElevenLabs, Grok, Soniox, Microsoft Azure Speech|

## 星数曲线

```mermaid
xychart-beta
    title "yuzen9622/mm2t 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-06", "2026-12-14", "2026-12-16", "2026-12-21"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-22 22 → 2026-12-21 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `78a72d555c7d` · [字段定义](../../DATASET.md)*
