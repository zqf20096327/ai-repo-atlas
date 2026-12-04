# Jellman86/YetAnother-WhosAtMyFeeder

⭐ 66 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder) · 个人维护

**为 Frigate NVR 摄像头喂鸟器提供本地鸟类识别与访客记录面板**

面向使用 Frigate NVR 与喂鸟器摄像头的家庭用户：通过本地模型（默认 MobileNet V2，可切换）对相机事件中的鸟类进行分类，保存照片与到访历史，提供仪表盘、审阅队列、人工纠正物种、可选视频抽帧分析，以及花园动物 beta 识别。部署为 Docker Compose 单容器，通过 MQTT 连接 Frigate，可集成 BirdNET-Go、Home Assistant，并提供可共享的只读访客视图与 MIT 许可。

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

- 本地模型分类 Frigate 事件中的鸟类，默认捆绑 MobileNet V2
- 支持 CPU、Intel GPU/NPU 与 NVIDIA GPU 运行，提供对应镜像变体
- 保留照片与到访历史，支持人工纠正物种与照片计数
- 可连接 BirdNET-Go、Home Assistant 与通知服务

## 适用场景

- 在家庭喂鸟器摄像头画面中自动识别来访鸟类
- 记录并回看鸟类到访照片、视频与历史
- 将识别结果接入 Home Assistant 或接收通知
- 搭建可分享的只读访客仪表盘

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L4:  AI-powered bird feeder classification for Frigate NVR
> L17: YA-WAMF identifies birds in Frigate NVR events using local models.
> L29: - **Identify locally:** choose a model and validate it on your CPU, Intel GPU/NPU or NVIDIA GPU.

## 星数曲线

```mermaid
xychart-beta
    title "Jellman86/YetAnother-WhosAtMyFeeder 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-12", "2026-11-19", "2026-11-21", "2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 59 --> 67
    line [60, 61, 62, 63, 64, 65, 66, 66]
```

2026-11-01 60 → 2026-12-04 66（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `55304ccccdc3` · [字段定义](../../DATASET.md)*
