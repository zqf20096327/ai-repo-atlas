# fishaudio/fish-audio-hermes

⭐ 65 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/fishaudio/fish-audio-hermes) · [官网](https://fish.audio) · 组织维护 · 中文 README

**Hermes Agent 的 Fish Audio 官方插件：语音说话与听写**

由 Fish Audio 维护的 Hermes Agent 官方插件，通过 API 接入 Fish Audio 语音模型：支持 80+ 语言的表情化语音合成、情感与停顿标记（[excited]、<whisper> 等）、声音克隆与文字描述设计声音、社区声音库检索、语音转文字与实时听写、带说话人/时间戳/SRT 字幕的转录。提供 /fish 系列 chat 命令、fish_audio 工具集与脚本化 CLI 命令；合成、转录、克隆按 API 计费，需要 Fish Audio API key，依赖 Hermes >= 0.21.5。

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

- 支持 Fish Audio S3/S2/Drama 3 模型的表情化语音与多说话人对话
- 声音克隆、文字描述设计声音、社区声音库检索与别名管理
- 转录支持说话人分离、时间戳与 SRT/WebVTT 字幕输出
- 发音词典 fish_pronunciations 支持版本管理与按 profile 设默认

## 适用场景

- 让 Hermes agent 用语音回复消息和朗读内容
- 在聊天中对会议录音转文字并生成字幕
- 给客服或角色 agent 克隆/设计专属声音
- 定时生成语音晨报（结合 Hermes cron）

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7: The official Fish Audio plugin for Hermes Agent,
> L8: maintained by Fish Audio. It works in the Hermes CLI, every messaging app Hermes supports and the Desktop app.
> L63: |**Expressive speech**|Fish Audio S3 and S2 models follow emotion and delivery cues such as `[excited]`, `[whisperi

## 星数曲线

```mermaid
xychart-beta
    title "fishaudio/fish-audio-hermes 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 61 --> 66
    line [63, 62, 64, 65, 64, 65, 65]
```

2026-11-20 63 → 2026-11-29 65（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f962e3ea0974` · [字段定义](../../DATASET.md)*
