# Jellman86/YetAnother-WhosAtMyFeeder

⭐ 77 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder) · [官网](https://yetanotherwhosatmyfeeder.pownet.uk) · 个人维护

**为 Frigate NVR 摄像头喂鸟器提供本地鸟类识别与访问记录看板**

YA-WAMF 从 Frigate NVR 事件中识别鸟类：使用本地模型（默认捆绑 MobileNet V2，可经模型管理器更换并验证）在 CPU、Intel GPU/NPU 或 NVIDIA GPU 上分类，保存照片与访问历史，支持与 BirdNET-Go 鸣叫匹配、家庭动物识别 beta、Home Assistant 集成、社区科学导出，以及可分享的只读访客视图。以 Docker Compose 单容器部署，需已启用鸟类检测与 MQTT 的 Frigate；ARM64（树莓派）指南为尽力而为且硬件未经维护者验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型鸟类分类，默认 MobileNet V2，模型可更换并做兼容性验证
- CPU、Intel GPU/NPU、NVIDIA GPU 硬件加速，另有 CPU/Intel/CUDA 专用镜像
- 访问历史、实地日志、审核队列与可分享的只读访客视图
- 集成 BirdNET-Go、Home Assistant、通知与社区科学导出

## 适用场景

- 在喂鸟器摄像头前自动识别来访鸟类并留档
- 管理花园动物识别与访问历史记录
- 向家人分享只读的访客看板
- 将鸟类观测数据导出到社区科学项目

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L4:  AI-powered bird feeder classification for Frigate NVR
> L17: YA-WAMF identifies birds in Frigate NVR events using local models.
> L29: - **Identify locally:** choose a model and validate it on your CPU, Intel GPU/NPU or NVIDIA GPU.

## 星数曲线

```mermaid
xychart-beta
    title "Jellman86/YetAnother-WhosAtMyFeeder 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 64 --> 78
    line [65, 66, 67, 68, 69, 70, 73, 75, 74, 75, 76, 77, 77]
```

2026-12-01 65 → 2026-12-31 77（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `62b96337ac5e` · [字段定义](../../DATASET.md)*
