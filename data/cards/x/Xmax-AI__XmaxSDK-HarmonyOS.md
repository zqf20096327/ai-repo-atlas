# Xmax-AI/XmaxSDK-HarmonyOS

⭐ 40 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Xmax-AI/XmaxSDK-HarmonyOS) · [官网](https://platform.xmax.ai/docs) · 组织维护 · 中文 README

**为 HarmonyOS 开发者提供实时交互式视频生成接入的 SDK**

面向 HarmonyOS 5.1+ 平台的 ArkTS 原生 SDK，通过 Xmax 模型实现实时交互式视频生成，管线覆盖媒体采集、视频流传输、逐帧生成与端上渲染。开发者需从 Xmax Platform 获取 API key，以 HAR 包形式手动集成，并依赖 VolcEngine RTC SDK 与腾讯云 COS SDK。提供角色替换、虚拟试衣、视频风格化、AI 陪伴、Live Photo 等示例场景及 X-Lab 示例工程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端管线：媒体采集、视频流、逐帧生成、端上渲染
- 端到端延迟为数百毫秒级，支持最高 1080p 实时生成（L99-L101）
- 以 HAR 包分发，手动集成 VolcEngine RTC 依赖
- 提供 X-Lab 完整示例工程（摄像头/静态图/本地视频输入）

## 适用场景

- 在直播画面中实时替换角色或服装
- 按参考图对视频进行风格化重绘
- 在应用内嵌入可交互的虚拟角色
- 通过绘制运动轨迹让静态图像动起来

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: We introduce XmaxSDK, a native HarmonyOS SDK designed for real-time interactive video generation via Xmax models. Xm
> L106: - An Xmax API key from the Xmax Platform

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/XmaxSDK-HarmonyOS 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-19", "2026-12-25"]
    y-axis "stars" 38 --> 41
    line [40, 39, 40, 40]
```

2026-11-26 40 → 2026-12-25 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `8e4efa2acb22` · [字段定义](../../DATASET.md)*
