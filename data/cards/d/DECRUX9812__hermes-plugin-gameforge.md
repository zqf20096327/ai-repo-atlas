# DECRUX9812/hermes-plugin-gameforge

⭐ 59 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/DECRUX9812/hermes-plugin-gameforge) · 个人维护

**Hermes Agent 的游戏开发插件：生成素材、多引擎构建、自动试玩**

以 Hermes Agent 标准插件形式（plugin.yaml + register）提供的游戏开发工具集，包含 9 个工具：程序化音效/音乐/NPC 语音、像素精灵与瓦片集、低多边形 3D 模型生成、Web/Godot/Unity 引擎脚手架、无头浏览器自动试玩测试与导出打包。默认纯离线运行（Python + Pillow），AI 提供商（Tripo、fal.ai、Meshy、ElevenLabs、Edge TTS）为可选升级项。附 10 个技能教 agent 工作流，资产台账记录生成配方与许可证。外部引擎（Godot/Unity/Blender 等）按需调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个工具覆盖音效、音乐、语音、精灵、瓦片、3D、引擎、试玩、导出
- 默认离线运行，AI 提供商均为可选（API key 存 .env）
- playtester 以 explorer/monkey/vision-LLM agent 三种方式试玩构建并输出 HTML/JSON 报告
- 同一 level 设计文件可同时生成 Web、Godot 4、Unity 三种构建

## 适用场景

- 让 AI agent 一句话生成可玩的游戏构建并自动试玩测试
- 为 Godot/Unity 项目程序化生成精灵、瓦片集与音效资产
- 自动导出 PWA、itch.io 包或 Capacitor 安卓/iOS 包装

## 场景标签

`代码生成` `语音合成` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **The game-development plugin for Hermes Agent.**
> L11: Nothing touches Hermes core: it is a standard `plugin.yaml` + `register(ctx)` plugin.
> L32: Ten bundled skills teach the agent the workflows: `gameforge:game-studio` (idea → shipped),

## 星数曲线

```mermaid
xychart-beta
    title "DECRUX9812/hermes-plugin-gameforge 星数(近 16 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 39 --> 60
    line [41, 42, 43, 44, 40, 46, 47, 48, 49, 50, 51, 54, 57, 58, 59, 59]
```

2026-10-27 41 → 2026-11-29 59（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5f5862e3af9e` · [字段定义](../../DATASET.md)*
