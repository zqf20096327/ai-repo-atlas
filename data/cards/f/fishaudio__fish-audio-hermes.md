# fishaudio/fish-audio-hermes

⭐ 362 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/fishaudio/fish-audio-hermes) · [官网](https://fish.audio) · 组织维护

**为 Hermes agent 接入 Fish Audio 语音合成与语音识别的插件**

Fish Audio 官方维护的 Hermes Agent 插件，让 agent 具备语音输出与语音输入能力：支持 Fish Audio S3/S2/Drama 3 模型的情感与停顿标签合成、80+ 语言、流式语音回复、社区语音库检索、短样本克隆与文字描述设计语音、语音笔记与实时听写转录（含说话人、时间戳、SRT 字幕）。提供 /fish 系列聊天命令、hermes fish CLI 脚本命令与 fish_audio 工具集；合成、转录、克隆按量计费，需 Fish Audio API key。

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

- 通过 hermes plugins install 安装，一条命令启用插件与 Python 依赖
- S3/S2 模型支持情感与停顿标签，80+ 语言合成与流式语音输出
- 短样本语音克隆与文字描述设计语音，克隆删除经 Hermes 审批门
- fish_transcribe 输出说话人、时间戳与 SRT 字幕，支持实时听写

## 适用场景

- 让 Hermes agent 用可配置语音朗读回复和语音笔记
- 在聊天中搜索并切换社区语音或克隆自己的声音
- 对会议音频转录并生成带说话人的 SRT 字幕
- 用 cron 定时生成语音晨报简报

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7: The official Fish Audio plugin for Hermes Agent,
> L8: maintained by Fish Audio. It works in the Hermes CLI, every messaging app Hermes supports and the Desktop app.
> L56: at the prompt or pass `--yes`. Once Fish Audio is the provider, voice replies,

## 星数曲线

```mermaid
xychart-beta
    title "fishaudio/fish-audio-hermes 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 32 --> 394
    line [63, 62, 64, 65, 64, 65, 364, 362, 362]
```

2026-11-20 63 → 2026-12-05 362（+299）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b38c556aac61` · [字段定义](../../DATASET.md)*
