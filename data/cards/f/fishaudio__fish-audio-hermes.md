# fishaudio/fish-audio-hermes

⭐ 365 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/fishaudio/fish-audio-hermes) · [官网](https://fish.audio) · 组织维护

**让 Hermes agent 接入 Fish Audio 语音合成与转写的官方插件**

由 Fish Audio 维护的 Hermes Agent 官方插件，为 Hermes CLI、消息应用与桌面端提供语音能力：基于 Fish Audio S3/S2/Drama 3 模型的情感化语音合成（80+ 语言）、短样本声音克隆与文字描述的声音设计、实时听写与带说话人/时间戳/SRT 字幕的转写。通过 /fish 命令与 fish_audio 工具集调用，支持语音库搜索、声音别名、发音词典与定时语音播报；合成、转写、克隆按 Fish Audio 计费，需 API key，要求 Hermes >= 0.21.5。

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

- 提供语音合成、克隆、设计、实时听写与转写（含说话人与 SRT 字幕）
- /fish 命令族与 fish_audio 工具集（fish_speak/fish_transcribe 等）
- 可复用发音词典（多版本管理，删除需 Hermes 审批）
- 脚本化 CLI（--json 输出、不交互）与定时语音播报

## 适用场景

- 让 Hermes agent 用自然语音回复消息或朗读内容
- 把会议录音转成带说话人与字幕的文本
- 克隆或设计专属声音并保存为别名在对话中使用

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7: The official Fish Audio plugin for Hermes Agent,
> L16: hermes plugins install fishaudio/fish-audio-hermes --enable --yes-deps

## 星数曲线

```mermaid
xychart-beta
    title "fishaudio/fish-audio-hermes 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 34 --> 398
    line [64, 65, 364, 362, 360, 359, 360, 361, 360, 362, 363, 365, 366, 367, 368, 367, 365, 365]
```

2026-11-27 64 → 2026-12-26 365（+301）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d1519c55f6b6` · [字段定义](../../DATASET.md)*
