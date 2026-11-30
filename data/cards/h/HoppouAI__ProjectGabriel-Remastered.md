# HoppouAI/ProjectGabriel-Remastered

⭐ 33 · Python · AGPL-3.0 · 推送 2026-11-08 · [GitHub](https://github.com/HoppouAI/ProjectGabriel-Remastered) · [官网](https://hoppou.ai) · 组织维护

**给 VRChat 玩家的开源实时 AI 伴侣，语音对话+视觉+OSC 控制**

面向 VRChat 用户的开源 AI 伴侣应用：通过 Gemini Live 原生音频流实现实时语音对话，YOLO 屏幕捕捉识别并跟随人物，经 OSC 接口控制虚拟形象完成行走、跳跃、打字等动作，并具备跨会话持久记忆、人格切换、世界导航、Discord 机器人与 WebUI。VRChat 为可选，Discord/WebUI/本地后端均可独立运行。需 Gemini API key 与 Windows 环境，Python 3.11/3.12；可选本地后端用 LM Studio 与 parakeet.cpp。生成式全身动作在 motion-server 分支。安装方式为下载 GitHub Release 后运行 setup.bat。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini Live 原生音频流实时语音对话（8 种内置语音）
- YOLO 人物/人脸识别与 OSC 虚拟形象全身控制
- 跨会话持久记忆、人格切换与 Mind 会后反思学习机制
- Discord 机器人、WebUI 与插件系统，VRChat 为可选

## 适用场景

- 在 VRChat 里拥有一个能听会说、会走动的 AI 伴侣
- 通过 Discord 或 WebUI 与同一个 AI 语音对话
- 用插件系统扩展自定义工具、语音与功能

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: A real-time AI companion built for VRChat. Gabriel walks around, talks to people, remembers who they are, and has h
> L25:  Gemini Live audio Real-time voice conversations powered by Gemini. Gabriel talks naturally with one of eight built

## 星数曲线

```mermaid
xychart-beta
    title "HoppouAI/ProjectGabriel-Remastered 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-29", "2026-11-30"]
    y-axis "stars" 24 --> 34
    line [25, 27, 25, 30, 31, 32, 33, 33]
```

2026-10-28 25 → 2026-11-30 33（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-27 · 置信度 mid · 依据 README sha `21e0c89a9120` · [字段定义](../../DATASET.md)*
