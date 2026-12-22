# kakarot0105/mac-picks-up

⭐ 5 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/kakarot0105/mac-picks-up) · 个人维护

**让 Mac 通过 FaceTime 接听电话并用语音执行任务的助手**

运行在 Mac mini 上的语音助手 Goffy：用户用 iPhone 打 FaceTime，它自动接听（仅限白名单来电者）并对话，同时通过 claude 命令行在后台执行任务（改网站、查询进度、取消任务），任务等待超时还能主动回拨。语音链路默认走 Gemini Live（响应小于 1 秒），额度用尽或断网时切换到本机免费备援：Whisper（听）+ Gemma 3 4B via Ollama（脑）+ Kokoro（说），约 1.5 秒。需 Apple Silicon Mac、FaceTime、BlackHole 虚拟音频线与claude CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FaceTime 来电自动接听，白名单外来电仅收到固定拒绝语音
- 对话中可启动 Claude Code 后台任务并等待 30 分钟未响应时回拨
- Gemini Live 不可用时自动切换本机 Whisper+Gemma 3+Kokoro 备援链路
- 首词延迟优化至约 1.0–1.5 秒（草稿预启动、小模型先行识别）

## 适用场景

- 出门在外用电话遥控家里的 Mac 干活
- 让 Claude Code 卡在等权限时主动打电话提醒我
- 无网络或 Gemini 额度耗尽时仍能用本机模型通话

## 场景标签

`语音 Agent` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **FaceTime your Mac. It answers, talks back, and does real work for you.**
> L5: Goffy is a voice assistant that lives on a Mac mini. You call it from your iPhone like you would
> L33: iPhone ──FaceTime──► Mac mini FaceTime ──BlackHole 2ch──► goffy.py ──► Gemini Live (voice, <1 s)
> L38: Whisper (ears) + Gemma 3 4B in Ollama (brain) + Kokoro (voice). See "Backup voice" below.

## 星数曲线

```mermaid
xychart-beta
    title "kakarot0105/mac-picks-up 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-20", "2026-12-22"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-14 3 → 2026-12-22 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `7ecc04ed391c` · [字段定义](../../DATASET.md)*
