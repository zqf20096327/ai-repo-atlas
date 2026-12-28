# fishaudio/fish-audio-hermes

⭐ 366 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/fishaudio/fish-audio-hermes) · [官网](https://fish.audio) · 组织维护

**让 Hermes agent 说话与听写的 Fish Audio 官方插件**

Fish Audio 官方维护的 Hermes Agent 插件，为 agent 接入 Fish Audio 语音服务：覆盖 80+ 语言的表情化语音合成、文字描述或短样本的声音设计与克隆、实时听写与带说话人/时间戳/SRT 字幕的转录。通过 /fish 系列聊天命令与 fish_audio 工具集操作，含语音库搜索、别名、发音词典、余额查询等功能；语音克隆与删除经 Hermes 审批门。合成与转录为计费调用，需 Fish Audio API key，STT 不支持自定义词表。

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

- 表情化语音合成：支持 [excited]、[whispering] 等情绪标记与多说话人对话
- 声音克隆与文字描述式声音设计，克隆/删除经 Hermes 审批门
- 实时听写（transcribe-stream-2）与带说话人、时间戳、SRT 字幕的转录
- 发音词典：版本化规则列表，支持别名与可复用发音配置

## 适用场景

- 让 Hermes agent 用语音回复消息或朗读内容
- 给聊天中的语音笔记生成带字幕的转录
- 为客服 agent 设计专属声音并克隆自定义音色
- 定时生成语音晨报简报

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7: The official Fish Audio plugin for Hermes Agent,
> L63: |**Expressive speech**|Fish Audio S3 and S2 models follow emotion and delivery cues such as `[excited]`, `[whisperi
> L68: |**Speech-to-text**|Voice notes use `transcribe-2-pro`. Live dictation uses native realtime (`transcribe-stream-2`)

## 星数曲线

```mermaid
xychart-beta
    title "fishaudio/fish-audio-hermes 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 35 --> 398
    line [65, 364, 362, 360, 359, 360, 361, 360, 362, 363, 365, 366, 367, 368, 367, 365, 366, 366]
```

2026-11-29 65 → 2026-12-28 366（+301）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9c45360fa3d1` · [字段定义](../../DATASET.md)*
