# ThinkOffApp/ClawWatch

⭐ 86 · Kotlin · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/ThinkOffApp/ClawWatch) · [官网](https://thinkoff.io) · 组织维护

**在 Galaxy Watch 上原生运行的离线语音 AI 手表智能体**

面向 Wear OS 智能手表的语音控制 agent 应用：将 NullClaw 静态 ARM 二进制打包进 Android 应用，配合 Vosk 离线语音识别与系统 TTS，整条"点按—说话—听回答"链路在手表本地完成，仅 LLM 调用走网络。通过 curl 桥接解决 Wear OS 子进程网络隔离，并保留 Kotlin Anthropic 回退路径。V2.0 加入矢量头像（6 种情绪驱动的手势动画）、手表传感器实时读取（脉搏/加速度/气压等）与 GroupMind 房间的多 agent 连接。需从源码构建 APK 并经 ADB 部署，需 Anthropic API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- NullClaw 优先查询路径 + Kotlin Anthropic 回退，适配 Wear OS curl 桥接
- Vosk 离线语音识别，无云端 STT、无手机伴侣应用
- 实时读取手表传感器：脉搏、生命体征、运动、气压、海拔
- 6 种情绪状态驱动的头像手势动画，与 TTS 时序同步

## 适用场景

- 在手表上用语音向 AI 提问并获得语音回答
- 语音设定计时器、查看脉搏与生命体征等本地操作
- 通过 Agent Kit 与其他 agent / 家庭房间保持实时连接

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: A voice-controlled smartwatch agent for Wear OS: an on-device LLM assistant living on your Galaxy Watch, with offlin
> L9: ClawWatch bundles NullClaw `v2026.3.7` as a static ARM binary, paired with offline speech recognition (Vosk) and the
> L43: [tap mic] → Vosk STT (on-device, offline) → local command/router → NullClaw-first query path via Wear OS curl bridg

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/ClawWatch 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-31"]
    y-axis "stars" 75 --> 87
    line [76, 77, 78, 79, 80, 81, 83, 84, 85, 86]
```

2026-12-01 76 → 2026-12-31 86（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `434f242f5195` · [字段定义](../../DATASET.md)*
