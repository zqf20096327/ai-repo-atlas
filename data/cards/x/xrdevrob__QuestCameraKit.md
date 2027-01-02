# xrdevrob/QuestCameraKit

⭐ 589 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/xrdevrob/QuestCameraKit) · [官网](https://bento.me/xrdevrob) · 个人维护

**Quest 3 视觉 MR 示例集：相机取色、检测、QR、AI 问答**

面向 Meta Quest 3/3S 开发者的 Unity 6 示例与模板项目集合，基于 Meta XR SDK/MRUK 210 的 Passthrough Camera API。包含六个场景：实时取色、端侧 YOLOv9 目标检测（Unity Inference Engine、Burst CPU）、零依赖 QR 空间追踪、双目 passthrough 着色器效果、语音+图像 Vision LLM 问答、WebRTC 相机视频串流。提供 Unity Setup & Diagnostics 面板、一键合并 APK 构建、Release 预构建 APK 侧载安装；AI 功能需自行配置 API key（gitignored）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个可运行示例场景合并为一个带 Sample Hub 的 APK
- 端侧 YOLOv9 目标检测经 Unity Inference Engine 运行于 Burst CPU
- 基于 Meta MRUK MRUKTrackable 的零第三方依赖 QR 空间追踪
- Vision LLM 问答支持 OpenAI、Gemini 及本地 OpenAI 兼容服务

## 适用场景

- 学习 Quest Passthrough Camera API 的相机访问与空间追踪用法
- 在头显中体验对真实世界的语音提问与视觉回答
- 将 Quest 相机画面通过 WebRTC 串流到桌面端
- 复用双目 passthrough 着色器库到自己的 MR 场景

## 场景标签

`目标检测` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: Unity 6 samples for **Meta Quest 3** and **Quest 3S** powered by **Meta XR SDK / MRUK 210** (`PassthroughCameraAcces
> L59: |2. Object detection|On-device YOLOv9 (Burst CPU) → stabilized 3D bounding markers|`ObjectDetection`|
> L99: Record a spoken question, transcribe it, capture an aspect-preserving frame (`768 px` max edge) from `PassthroughCa

## 星数曲线

```mermaid
xychart-beta
    title "xrdevrob/QuestCameraKit 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 585 --> 590
    line [587, 588, 586, 587, 588, 589, 589]
```

2026-12-04 587 → 2027-01-02 589（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7b07c833b2af` · [字段定义](../../DATASET.md)*
