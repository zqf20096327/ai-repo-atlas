# Jellman86/YetAnother-WhosAtMyFeeder

⭐ 77 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder) · [官网](https://yetanotherwhosatmyfeeder.pownet.uk) · 个人维护

**为 Frigate NVR 提供自托管鸟类与野生动物识别**

YA-WAMF 是面向 Frigate NVR 的自托管鸟类与花园野生动物识别应用：使用本地 ONNX、OpenVINO、CUDA、TFLite 模型对摄像头事件做识别，保留照片与到访历史，匹配 BirdNET-Go 鸟鸣音频，并集成 Home Assistant 通知。提供仪表盘、 Explorer 人工复核与物种纠正、收藏归档、访客只读视图分享。部署为 Docker Compose 单容器；Raspberry Pi ARM64 提供独立指南且硬件未经维护者验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 ONNX、OpenVINO、CUDA、TFLite 模型做鸟类识别
- 集成 Frigate NVR 事件摄取与 BirdNET-Go 音频匹配
- Model manager 模型选择与兼容性校验
- Home Assistant 集成与访客只读分享视图

## 适用场景

- 在后院喂鸟器摄像头上自动识别来访鸟类并记录历史
- 与 Home Assistant 家庭自动化联动通知
- 分享只读访客视图给家人朋友查看花园访客

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L17: YA-WAMF identifies birds and garden wildlife in Frigate NVR events using
> L31: - **Identify locally:** choose a model and validate it on your CPU, Intel GPU/NPU or NVIDIA GPU.

## 星数曲线

```mermaid
xychart-beta
    title "Jellman86/YetAnother-WhosAtMyFeeder 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 65 --> 78
    line [66, 67, 68, 69, 70, 73, 75, 74, 75, 76, 77, 77]
```

2026-12-02 66 → 2027-01-01 77（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `50e7fca7d1ad` · [字段定义](../../DATASET.md)*
