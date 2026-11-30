# Jellman86/YetAnother-WhosAtMyFeeder

⭐ 65 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder) · 个人维护

**为 Frigate NVR 摄像头本地识别喂鸟器访客鸟类**

YA-WAMF 是面向 Frigate NVR 的鸟类分类应用：读取 Frigate 事件，用本地 TFLite 模型（内置 MobileNet V2，可通过 Model manager 更换）识别鸟类，保留照片与访问历史，提供实时仪表盘、复核队列、物种纠错与可分享的只读视图。依赖 Docker Compose、启用鸟类检测的 Frigate 与 MQTT broker。另支持 Garden animals 测试版动物识别、BirdNET-Go 与 Home Assistant 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地模型推理，支持 CPU、Intel GPU/NPU 与 NVIDIA GPU 加速
- 内置 MobileNet V2，Model manager 可更换并验证模型
- 访问历史、媒体归档与保留策略管理
- 可分享的只读访客视图与隐私访问控制

## 适用场景

- 为庭院喂鸟器摄像头自动记录来访鸟类
- 本地保存并复核鸟类照片与访问历史
- 把访客仪表盘分享给家人朋友

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L4:  AI-powered bird feeder classification for Frigate NVR
> L10: YA-WAMF identifies birds in Frigate NVR events using local models.
> L22: - **Identify locally:** choose a model and validate it on your CPU, Intel GPU/NPU or NVIDIA GPU.

## 星数曲线

```mermaid
xychart-beta
    title "Jellman86/YetAnother-WhosAtMyFeeder 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-12", "2026-11-19", "2026-11-21", "2026-11-30"]
    y-axis "stars" 59 --> 66
    line [60, 61, 62, 63, 64, 65]
```

2026-10-28 60 → 2026-11-30 65（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6ad8caf219e8` · [字段定义](../../DATASET.md)*
