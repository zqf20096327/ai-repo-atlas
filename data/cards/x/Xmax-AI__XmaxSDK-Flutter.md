# Xmax-AI/XmaxSDK-Flutter

⭐ 41 · Dart · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Xmax-AI/XmaxSDK-Flutter) · [官网](https://platform.xmax.ai/docs) · 组织维护 · 中文 README

**面向 Flutter 开发者的实时交互式视频生成 SDK**

XmaxSDK 是接入 Xmax 模型的 Flutter SDK，实现媒体采集、视频流传输、逐帧生成与端上渲染的端到端管线，开发者用它把低延迟视频变换集成到创作类应用中。提供角色替换、虚拟试衣、视频重绘风格、AI 伴侣等场景能力，通过提示词与参考图控制生成。要求 Flutter 3.35+/Dart 3.9+/iOS 15+/Android API 26+，需要 Xmax API key，依赖 Agora RTC SDK 与腾讯云 COS SDK，MIT 许可。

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

- 端到端管线：媒体采集、视频流、逐帧生成、端上渲染
- 四个内置实时用例：角色替换、虚拟试衣、视频重绘、AI 伴侣
- 端到端延迟为数百毫秒，支持最高 1080p 实时生成
- 支持参考图加提示词控制生成结果

## 适用场景

- 直播中实时将人物替换为指定角色
- 视频会议/直播中实时更换服装
- 按参考图风格实时重绘视频画面
- 在摄像头画面中生成可手势互动的虚拟角色

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L10: We introduce XmaxSDK, a Flutter SDK designed for real-time interactive video generation via Xmax models. XmaxSDK im
> L96: - An Xmax API key
> L244: - <ins> Agora RTC SDK </ins> enables low-latency, real-time audio and video communication.

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/XmaxSDK-Flutter 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-16", "2026-12-25"]
    y-axis "stars" 40 --> 43
    line [41, 42, 41, 41]
```

2026-11-26 41 → 2026-12-25 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a2c125ae99f6` · [字段定义](../../DATASET.md)*
