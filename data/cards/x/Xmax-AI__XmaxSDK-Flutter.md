# Xmax-AI/XmaxSDK-Flutter

⭐ 42 · Dart · MIT · 推送 2026-11-12 · [GitHub](https://github.com/Xmax-AI/XmaxSDK-Flutter) · [官网](https://platform.xmax.ai/docs) · 组织维护 · 中文 README

**Flutter 开发者的实时交互式 AI 视频生成 SDK**

面向 Flutter 开发者的 SDK，接入 Xmax 模型实现实时交互式视频生成：管线覆盖媒体采集、视频流传输、逐帧生成与端侧渲染，提供角色替换、虚拟试衣、视频风格重绘、AI 伴侣等场景能力。前置条件包括 Flutter 3.35+、iOS 15/Android API 26、Java 17 及 Xmax API key，通过 CocoaPods/SPM 与 Gradle 完成宿主配置，需声明相机与麦克风权限。依赖 Agora RTC SDK 与腾讯云 COS SDK。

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

- 端到端管线：媒体采集→流传输→逐帧生成→端侧渲染
- 支持角色替换、虚拟试衣、视频重绘、AI 伴侣等实时场景
- 提供完整 iOS/Android 示例工程（X-Lab）
- 依赖 Agora RTC 与腾讯云 COS 实现低延迟通信与对象存储

## 适用场景

- 在直播或摄像头画面中实时把人物替换为指定角色
- 用参考图对视频人物进行虚拟试衣
- 按参考图风格对视频做实时重绘
- 在应用中召唤虚拟角色并用手势互动

## 场景标签

`视频生成` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: We introduce XmaxSDK, a Flutter SDK designed for real-time interactive video generation via Xmax models. XmaxSDK im
> L92: - Flutter 3.35 or later

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/XmaxSDK-Flutter 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-29", "2026-12-01"]
    y-axis "stars" 39 --> 43
    line [40, 42, 40, 41, 42, 42]
```

2026-10-29 40 → 2026-12-01 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `89537fe52158` · [字段定义](../../DATASET.md)*
