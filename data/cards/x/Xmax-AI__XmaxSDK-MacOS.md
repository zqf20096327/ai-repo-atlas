# Xmax-AI/XmaxSDK-MacOS

⭐ 20 · Swift · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Xmax-AI/XmaxSDK-MacOS) · [官网](https://platform.xmax.ai/docs) · 组织维护 · 中文 README

**给 macOS 开发者接入 Xmax 实时交互式视频生成的 SDK**

面向 macOS 平台的 Swift SDK，通过 Xmax 模型实现实时交互式视频生成，覆盖媒体采集、视频流传输、逐帧生成与本地渲染的端到端流程。提供角色替换、虚拟试穿、视频风格重绘、AI 虚拟角色互动四类用例，端到端延迟为数百毫秒量级，支持最高 1080p 实时生成。需 macOS 13.0+、Swift 6、Xcode 26+ 及 Xmax API key，经 Swift Package Manager、CocoaPods 或手动集成 xcframework 引入，依赖 Agora RTC 与腾讯云 COS SDK。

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

- 端到端流程：媒体采集→视频流→逐帧生成→设备端渲染
- 四类实时视频用例：角色替换、虚拟试穿、风格重绘、AI 伴侣
- 支持 Swift Package Manager、CocoaPods 与手动 xcframework 集成
- 运行时传入 API key 或使用短期临时密钥的认证方式

## 适用场景

- 在直播画面中实时将人物替换为指定角色
- 视频通话或拍摄中实时更换服装
- 将摄像头画面实时转换为特定艺术风格
- 在摄像头画面中召唤虚拟角色并以手势互动

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: We introduce XmaxSDK, a macOS SDK designed for real-time interactive video generation via Xmax models. XmaxSDK imple
> L84:  End-to-end latency is measured in hundreds of milliseconds, ensuring that updates to generation conditions and int
> L93: - An Xmax API key

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/XmaxSDK-MacOS 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-16", "2026-12-20"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-11-21 21 → 2026-12-20 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e9f9aa354c88` · [字段定义](../../DATASET.md)*
