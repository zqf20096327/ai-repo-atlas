# TryllEngine/tryll-unity-plugin

⭐ 13 · C# · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/TryllEngine/tryll-unity-plugin) · [官网](https://www.tryllengine.com) · 组织维护

**在玩家本机运行 LLM 与语音模型的 Unity 插件**

com.tryll.client Unity 包：在本机运行语言、语音转文本、文本转语音模型，通过工作流驱动的 agent 接入游戏，实现端侧 AI NPC，无云端调用。由 Unity Package Manager 通过 git URL 安装，Welcome 窗口接受许可后按版本下载 Tryll server（按机器共享），插件与 server 版本需一致否则报协议不匹配错误。仅支持 Unity 6000.3+ 与 Windows x64；遥测随运行时许可默认开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在本机运行 LLM、STT、TTS 模型，无云端调用
- 工作流驱动的 agent 接入 Unity 游戏逻辑
- 通过 Package Manager git URL 安装，server 按版本一次下载多项目共享
- 插件与 server 版本强制一致（不匹配报错 5004）

## 适用场景

- 给游戏 NPC 添加端侧对话与语音能力
- 在无网络环境下为玩家提供模型推理
- Unity 项目接入本地 agent 工作流

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: Tryll runs language, speech-to-text and text-to-speech models on the player's own machine, and
> L4: connects them to your game through workflow-driven agents. This repository is the Unity package
> L8: - **Platform:** Windows x64 (the Tryll server is Windows-only today)

## 星数曲线

```mermaid
xychart-beta
    title "TryllEngine/tryll-unity-plugin 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9c2422163713` · [字段定义](../../DATASET.md)*
