# onehumanbeing/stackchan-agent

⭐ 3 · Python · MIT · 推送 2026-11-07 · [GitHub](https://github.com/onehumanbeing/stackchan-agent) · 个人维护 · 中文 README

**为 StackChan 机器人提供固件、CLI 与本地语音代理**

面向 M5Stack CoreS3 机器人（摄像头、麦克风、扬声器、头部与 STS 舵机手臂）的固件、JSON CLI 与本地语音代理三件套。工作方式：每轮将听到的语音加上摄像头帧发给 OpenAI 兼容视觉模型，模型逐行返回 say/face/gesture/head/arm 等原语步骤并即时执行。语音侧 whisper.cpp STT 与 Kokoro TTS 本地运行，支持 USB 串行与 WebSocket 两种通道，提供 LAN 内可访问的实时页面与 3D 孪生镜像，另支持 Claude API 通道与 tool 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐行流式执行模型输出的动作原语（say/face/gesture/head/arm）
- whisper.cpp STT 与 Kokoro TTS 本地运行，STT/TTS 不走云
- 24 种表情系统，可插拔面部风格，新增姿态无需改固件
- NDJSON CLI 可被 Claude Code/Codex 等编码代理直接驱动

## 适用场景

- 给 StackChan 机器人加上看、说、动的能力
- 通过语音让机器人识别人物动作并回应
- 用编码代理通过 JSON 命令控制机器人

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: **Give your StackChan a brain: it sees, talks and moves on its own.**
> L7: Firmware, a JSON CLI and a local voice agent that let an AI (Claude Code, Codex, or any OpenAI-compatible vision mod
> L46: - **Agent**: each turn sends what it heard plus the camera frame to the LLM. The answer streams back as one primiti

## 星数曲线

```mermaid
xychart-beta
    title "onehumanbeing/stackchan-agent 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0d8d6ef53575` · [字段定义](../../DATASET.md)*
