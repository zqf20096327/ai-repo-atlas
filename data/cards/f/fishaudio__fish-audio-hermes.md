# fishaudio/fish-audio-hermes

⭐ 363 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/fishaudio/fish-audio-hermes) · [官网](https://fish.audio) · 组织维护 · 中文 README

**让 Hermes agent 说与听的 Fish Audio 官方语音插件**

Fish Audio 官方维护的 Hermes Agent 插件，将 Fish Audio 接入为语音与转写提供方。提供情感标记驱动的表达性语音合成（80+ 语言）、流式语音回复、语音库搜索与别名、短样本克隆与文字描述生成声音、语音笔记与实时听写转写、发音词典，以及 /fish 系列命令和 fish_audio 工具集。需 Fish Audio API key，合成、转写、克隆按量计费；支持 CLI、消息渠道与 Desktop。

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

- 将 Fish Audio 设为 Hermes 的语音与转写提供方（/fish setup 引导配置）
- 支持情感/语气标记合成、多说话人对话、自定义发音与发音词典
- 语音库搜索、别名管理与短样本声音克隆（经 Hermes 审批门）
- 提供 CLI 脚本命令（speak/transcribe/voices 等，--json 输出）

## 适用场景

- 让 Hermes agent 用选定声音朗读回复和语音便签
- 为客服 agent 设计或克隆专属声音
- 转写会议音频并生成带说话人分段的 SRT 字幕
- 定时发送语音版晨报简报

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7: The official Fish Audio plugin for Hermes Agent,
> L8: maintained by Fish Audio. It works in the Hermes CLI, every messaging app Hermes supports and the Desktop app.
> L55: Audio the speech and transcription provider where none is set, and replaces another provider only if you confirm

## 星数曲线

```mermaid
xychart-beta
    title "fishaudio/fish-audio-hermes 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 32 --> 394
    line [63, 62, 64, 65, 64, 65, 364, 362, 360, 359, 360, 361, 360, 362, 362]
```

2026-11-20 63 → 2026-12-16 362（+299）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `371fc1b4bf6e` · [字段定义](../../DATASET.md)*
