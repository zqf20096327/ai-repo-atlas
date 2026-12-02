# Xmax-AI/XmaxSDK-iOS

⭐ 72 · Swift · MIT · 推送 2026-11-12 · [GitHub](https://github.com/Xmax-AI/XmaxSDK-iOS) · [官网](https://platform.xmax.ai/docs) · 组织维护 · 中文 README

**面向 iOS 开发者接入 Xmax 实时交互视频生成的原生 SDK**

XmaxSDK 是接入 Xmax 模型的原生 iOS SDK，覆盖媒体采集、视频流传输、逐帧生成与端侧渲染的完整管线，支持角色替换、虚拟试穿、视频风格重绘、AI 伴侣、动态照片等实时用例。通过 Swift Package Manager、CocoaPods 或手动集成安装，需 iOS 15.0+、Swift 6、Xcode 26 及 Xmax API key；依赖 Agora RTC SDK 与腾讯云 COS SDK，提供 UIKit/SwiftUI 双端接口、事件监听与资源清理机制。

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

- 端到端管线：媒体采集、流式传输、逐帧生成、端侧渲染
- 支持角色替换、虚拟试穿、风格重绘、AI 伴侣、动态照片五类实时用例
- 提供 UIKit 与 SwiftUI 两套视图接口及状态/帧/网络质量/性能告警监听器
- 支持 SPM、CocoaPods 与手动集成三种安装方式

## 适用场景

- 直播中实时将出镜者替换为指定虚拟形象
- 相机画面中实时换装并保持体型与动作
- 为应用添加参考图驱动的实时视频风格转换
- 在摄像头画面中召唤可与手势交互的虚拟角色

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L8: We introduce XmaxSDK, a native iOS SDK designed for real-time interactive video generation via Xmax models. XmaxSDK 
> L108: - An Xmax API key
> L117: XmaxSDK supports **Swift Package Manager**,

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/XmaxSDK-iOS 星数(近 9 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-12-02"]
    y-axis "stars" 66 --> 74
    line [67, 68, 69, 67, 71, 72, 73, 72, 72]
```

2026-10-30 67 → 2026-12-02 72（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6df47ab2e66e` · [字段定义](../../DATASET.md)*
