# fishaudio/fish-audio-hermes

⭐ 366 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/fishaudio/fish-audio-hermes) · [官网](https://fish.audio) · 组织维护

**让 Hermes agent 接入 Fish Audio 语音的官方插件**

Fish Audio 官方维护的 Hermes Agent 插件，为 Hermes 的 CLI、消息应用与桌面端提供语音能力：情感化 TTS（80+ 语言、情绪/口吻标签、多说话人）、语音克隆与语音设计、实时听写与带说话人/时间戳/SRT 的转录。通过 hermes plugins install 安装，需 Fish Audio API key；可设为 Hermes 的语音与转录提供方，支持 /fish 系列命令、fish_speak 等模型工具、发音词典与定时语音简报。合成与转录按 Fish 请求计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fish Audio S3/S2/Drama 3 模型支持情绪与逐词标签的多说话人语音
- 语音克隆与文字描述设计声音，克隆/删除经 Hermes 审批门
- 实时听写与 fish_transcribe 富转录（说话人、时间戳、SRT）
- fish_pronunciations 可复用发音词典，支持版本发布与冲突处理

## 适用场景

- 让 Hermes agent 用指定音色朗读回复或定时播报简报
- 把会议录音转录成带说话人与字幕的文本
- 为客服 agent 设计专属音色并克隆自有声音

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7: The official Fish Audio plugin for Hermes Agent,
> L8: maintained by Fish Audio. It works in the Hermes CLI, every messaging app Hermes supports and the Desktop app.

## 星数曲线

```mermaid
xychart-beta
    title "fishaudio/fish-audio-hermes 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 358 --> 369
    line [364, 362, 360, 359, 360, 361, 360, 362, 363, 365, 366, 367, 368, 367, 365, 366, 366]
```

2026-12-03 364 → 2027-01-02 366（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8b57e6e015c8` · [字段定义](../../DATASET.md)*
