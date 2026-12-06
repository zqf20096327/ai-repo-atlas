# Xmax-AI/XmaxSDK-HarmonyOS

⭐ 40 · TypeScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/Xmax-AI/XmaxSDK-HarmonyOS) · [官网](https://platform.xmax.ai/docs) · 组织维护 · 中文 README

**HarmonyOS 实时交互视频生成 SDK：接入 Xmax 模型 API**

面向 HarmonyOS 5.1+（ArkTS）开发者的原生 SDK，通过 Xmax 模型 API 实现实时交互视频生成：覆盖媒体采集、视频流、逐帧生成与端侧渲染的端到端管线。支持角色替换、虚拟换装、视频风格重绘、AI 伴伴、动态照片等场景，需在 Xmax 平台获取 API key，依赖 VolcEngine RTC SDK 与腾讯云 COS SDK。以 HAR 包分发，需手动集成，附带 XLab 示例工程，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端管线：媒体采集→视频流→逐帧生成→端侧渲染
- 角色替换、虚拟换装、风格重绘、AI 伴伴、动态照片等实时用例
- 端到端延迟为数百毫秒，支持最高 1080p 实时生成
- 以 HAR 形式分发，附 XLab 完整示例工程

## 适用场景

- 在直播或摄像头画面中实时替换人物为指定角色
- 短视频应用中实时换装或改换画面风格
- 在摄像头画面中召唤可手势交互的虚拟角色
- 通过绘制运动轨迹让静态图片动起来

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: We introduce XmaxSDK, a native HarmonyOS SDK designed for real-time interactive video generation via Xmax models. Xm
> L106: - An Xmax API key from the Xmax Platform
> L99:  End-to-end latency is measured in hundreds of milliseconds, ensuring that updates to generation conditions and int

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/XmaxSDK-HarmonyOS 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-11-19", "2026-12-06"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-06 38 → 2026-12-06 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `35e1bbdb93bd` · [字段定义](../../DATASET.md)*
