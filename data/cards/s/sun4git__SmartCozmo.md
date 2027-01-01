# sun4git/SmartCozmo

⭐ 10 · Python · Apache-2.0 · 推送 2026-10-29 · [GitHub](https://github.com/sun4git/SmartCozmo) · 个人维护

**给旧款 Cozmo 机器人装上 LLM 大脑，语音对话与动作执行**

非官方个人项目，将 Anki/DDL Cozmo 机器人改造为 LLM 驱动的语音助手：语音经 STT 转 LLM，LLM 通过工具调用决定说话与动作，由 PyCozmo 在真实机器人上执行，无需手机 App，整体运行在树莓派上。应用包含对话记忆、VAD 免提监听、唤醒词、视觉识别、手势库、低电量自动回充电座，并提供 Web 控制台与无硬件的模拟机器人后端。仅在树莓派 5 + 一个 Cozmo 上测试过，作者声明存在未打磨之处。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 工具调用循环驱动说话/手势/动作，PyCozmo 在真实机器人执行
- 模拟机器人后端（--simulate）可在无硬件的开发机上开发与演示
- 唤醒词 + VAD 免提语音模式，摄像头视觉与人物识别
- Web 控制台（Control Room）启动机器人、查看日志与对话、编辑 .env

## 适用场景

- 让闲置的旧 Cozmo 机器人重新具备语音对话能力
- 在树莓派上搭建语音助手与机器人玩具的结合
- 用模拟后端先开发调试机器人行为逻辑，再上真机

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Turn an old Anki/DDL **Cozmo** robot into an LLM-driven assistant — speak to
> L4: it, an LLM decides what it should say/do, and PyCozmo
> L5: executes it on the real robot. No phone/Cozmo app involved; everything runs
> L6: headless from a Raspberry Pi.
> L130: |Architecture, modes and tools|The engine loop, `--mode voice/vad/text/calibrate`, every tool the LLM can call, mo
> L132: |Conversation history and memory|The archive in `data/history/`, `memory.md`, suggested facts, search, privacy|

## 星数曲线

```mermaid
xychart-beta
    title "sun4git/SmartCozmo 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-10-28", "2026-11-06", "2026-11-08", "2026-12-30", "2027-01-01"]
    y-axis "stars" 7 --> 11
    line [8, 9, 8, 9, 10, 10]
```

2026-10-18 8 → 2027-01-01 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ddc00c0918a6` · [字段定义](../../DATASET.md)*
