# fishaudio/fish-audio-hermes

⭐ 361 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/fishaudio/fish-audio-hermes) · [官网](https://fish.audio) · 组织维护

**让 Hermes agent 说话与听话的 Fish Audio 官方插件**

Fish Audio 官方维护的 Hermes Agent 语音插件，为 Hermes CLI、消息应用与 Desktop 语音回复、朗读、语音笔记提供 TTS/STT 通道。支持 80+ 语言的表情语音（情绪/气声/笑等标签控制）、流式语音、社区语音库检索、短样本克隆与文字描述设计声音；语音笔记用 transcribe-2-pro 转写，实时听写逐词出字幕，可输出说话人分离与 SRT。需 Fish Audio API key，合成、转写、克隆按用量计费；发音词典、账户查询等工具免费。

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

- 表情语音：[excited]/[whispering] 等标签与 drama-3 自然语言导演控制
- 语音克隆与文字描述设计声音，删除操作经 Hermes 审批门
- 流式语音与实时听写（transcribe-stream-2 逐词字幕）
- fish_pronunciations 可复用发音词典，支持版本管理与冲突处理

## 适用场景

- 给 Hermes agent 配置语音回复与朗读能力
- 从聊天中搜索社区声音或克隆自己的声音
- 转写会议音频并生成带说话人与时间戳的字幕
- 定时生成口播简报（配合 Hermes cron）

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7: The official Fish Audio plugin for Hermes Agent,
> L8: maintained by Fish Audio. It works in the Hermes CLI, every messaging app Hermes supports and the Desktop app.
> L55: Audio the speech and transcription provider where none is set, and replaces another provider only if you confirm

## 星数曲线

```mermaid
xychart-beta
    title "fishaudio/fish-audio-hermes 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 32 --> 394
    line [63, 62, 64, 65, 64, 65, 364, 362, 360, 359, 360, 361]
```

2026-11-20 63 → 2026-12-12 361（+298）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `86006b3a0128` · [字段定义](../../DATASET.md)*
