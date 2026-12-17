# Martossien/transcria

⭐ 51 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Martossien/transcria) · 个人维护 · 中文 README

**自托管会议转录门户：录音转说话人标注转录稿、摘要与会议纪要**

基于 Flask + PostgreSQL 的自托管会议转录门户，在自有 GPU 上将长会议录音转为经 LLM 校正、按说话人归属的转录稿（SRT）、结构化摘要、质量报告与按会议类型的 Word 纪要，宣称无云端依赖。提供人在回路的工作流、GPU 队列调度、多用户角色访问、分布式部署与 GDPR 审计记录。界面与交付物支持法/英，0.4.3 起新增德/西/意（beta）。参考质量依赖需授权的 gated 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 音频预检模块：SNR/削波/风险标记、场景分析、Demucs 分离与 Silero VAD
- 人在回路流程：说话人音频片段核验、领域词典确认后再做最终转写
- GPU 队列与调度器，支持单机与分布式拓扑
- 会议接入：Jitsi/Visio/Zoom/Google Meet 四平台仅出站连接

## 适用场景

- 团队每周例行会议录音的批量转录与纪要生成
- 数据不能出内网的自托管语音转写部署
- 参会者分开转录并归属发言的多轨会议记录

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L14: **Self-hosted meeting transcription portal.** TranscrIA turns long meeting recordings into
> L50: |**0.4.7**|**The speaker-detection-by-default release** — `auto` diarization: **Nemotron 3** for 1 to 8 speakers (n
> L73: - **A real audio module, not an `ffmpeg` wrapper.** Acoustic preflight (SNR, clipping,

## 星数曲线

```mermaid
xychart-beta
    title "Martossien/transcria 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 46 --> 52
    line [47, 48, 49, 50, 51, 51]
```

2026-11-18 47 → 2026-12-17 51（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `cfc709f0588c` · [字段定义](../../DATASET.md)*
