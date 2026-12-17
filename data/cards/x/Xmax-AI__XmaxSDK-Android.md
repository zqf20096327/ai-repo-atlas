# Xmax-AI/XmaxSDK-Android

⭐ 82 · Kotlin · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Xmax-AI/XmaxSDK-Android) · [官网](https://platform.xmax.ai/docs) · 组织维护 · 中文 README

**Android 实时交互视频生成 SDK：接入 Xmax 模型**

面向 Android 开发者的原生 SDK，封装 Xmax 模型的端到端实时视频生成管线，覆盖媒体采集、视频流传输、逐帧生成与端侧渲染。支持角色替换、虚拟换装、视频风格化、AI 伴侣、Live Photo 等场景，通过提示词与参考图控制生成。经 Maven Central 分发，需 Android 6.0+、Kotlin 2.1.21、JDK 17 与 Xmax API key，依赖 Agora RTC 与腾讯云 COS SDK。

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

- 端到端管线：媒体采集、视频流、逐帧生成与端侧渲染
- 五种实时用例：角色替换、虚拟换装、风格化、AI 伴侣、Live Photo
- 经 Maven Central 分发，Gradle 一行接入
- 示例工程 XLab 覆盖摄像头、静态图片与本地视频输入

## 适用场景

- 直播中实时把画面人物替换为指定角色
- 短视频应用里做实时换装或风格化特效
- 在应用中让参考图角色进入摄像头画面并与用户互动

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: We introduce XmaxSDK, a native Android SDK designed for real-time interactive video generation via Xmax models. Xmax
> L108: - An Xmax API key
> L117: XmaxSDK is distributed through **Maven Central**.

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/XmaxSDK-Android 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 75 --> 83
    line [76, 77, 78, 79, 81, 82, 82]
```

2026-11-18 76 → 2026-12-17 82（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fc39008955e1` · [字段定义](../../DATASET.md)*
