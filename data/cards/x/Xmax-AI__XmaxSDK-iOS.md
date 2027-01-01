# Xmax-AI/XmaxSDK-iOS

⭐ 82 · Swift · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Xmax-AI/XmaxSDK-iOS) · [官网](https://platform.xmax.ai/docs) · 组织维护 · 中文 README

**iOS 开发者接入 Xmax 实时交互视频生成的原生 SDK**

面向 iOS 开发者的原生 SDK，接入 Xmax 模型实现实时交互式视频生成，覆盖媒体采集、视频流、逐帧生成与端上渲染的端到端流程。文档给出角色替换、虚拟换装、视频重绘、AI 伴侣、Live Photo 五类用例的提示词与参考图用法；要求 iOS 15+、Swift 6、Xcode 26 与 Xmax API key，支持 Swift Package Manager、CocoaPods 与手动集成三种接入方式，依赖 Agora RTC 与腾讯云 COS SDK。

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

- 端到端实时生成流程：媒体采集、视频流、逐帧生成、端上渲染
- 五种实时用例：角色替换、虚拟换装、视频重绘、AI 伴侣、Live Photo
- 支持 Swift Package Manager、CocoaPods 与手动 xcframework 集成
- 附带 X-Lab 示例工程，支持摄像头、静态图片与本地视频输入

## 适用场景

- 在直播或摄像头画面中实时替换人物为指定角色
- 让应用支持换装、风格化等实时视频变换效果
- 开发可与虚拟角色实时互动的 AI 伴侣应用

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: We introduce XmaxSDK, a native iOS SDK designed for real-time interactive video generation via Xmax models. XmaxSDK 
> L117: XmaxSDK supports **Swift Package Manager**,
> L108: - An Xmax API key

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/XmaxSDK-iOS 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 71 --> 83
    line [72, 73, 74, 77, 79, 78, 79, 80, 81, 82, 82]
```

2026-12-03 72 → 2027-01-01 82（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `33dd19d00998` · [字段定义](../../DATASET.md)*
