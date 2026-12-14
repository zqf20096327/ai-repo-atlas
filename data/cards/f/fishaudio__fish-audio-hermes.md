# fishaudio/fish-audio-hermes

⭐ 362 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/fishaudio/fish-audio-hermes) · [官网](https://fish.audio) · 组织维护

**让 Hermes agent 说与听的 Fish Audio 语音插件：TTS/STT/语音克隆**

Fish Audio 官方维护的 Hermes Agent 语音插件：为 agent 提供富有表现力的语音合成（S3/S2/Drama-3 模型，支持情绪与逐词标签，80+ 语言）、实时逐词听写与转写、从样本克隆声音或文字描述设计声音。提供 /fish 聊天命令、hermes fish 脚本化 CLI（--json、退出码稳定）与 fish_audio 工具集。合成/转写/克隆按 Fish API 计费，需 Fish Audio API key，部分操作经 Hermes 审批门控。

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

- 语音合成支持情绪/风格标签与多说话人对话及自定义发音
- 流式语音回复，CLI 语音模式与 Desktop 逐句播放
- 声音克隆、文字描述设计声音与社区声音库检索
- 转写含说话人分轮、时间戳与 SRT 字幕输出

## 适用场景

- 让 agent 以语音回复消息并朗读内容
- 把会议录音转成带说话人与字幕的文本
- 为支持 agent 设计专属声音
- 定时生成语音晨报推送

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7: The official Fish Audio plugin for Hermes Agent,
> L8: maintained by Fish Audio. It works in the Hermes CLI, every messaging app Hermes supports and the Desktop app.

## 星数曲线

```mermaid
xychart-beta
    title "fishaudio/fish-audio-hermes 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 32 --> 394
    line [63, 62, 64, 65, 64, 65, 364, 362, 360, 359, 360, 361, 360]
```

2026-11-20 63 → 2026-12-14 360（+297）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `65570ec0297a` · [字段定义](../../DATASET.md)*
