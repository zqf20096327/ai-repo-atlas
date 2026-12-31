# josete734/cometa

⭐ 20 · Rust · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/josete734/cometa) · [官网](https://josete734.github.io/cometa/) · 个人维护

**开源无人机地面站：视频遥测离线地图与机载视觉**

面向 Windows、掌机与 Apple Silicon Mac 的开源无人机地面站，在同一屏幕显示无人机视频与遥测（高度、速度、电量、位置），支持飞行录制与回放、离线地图与航线规划、内置带重量风与坠机的 3D 飞行模拟器（F9 进入，可离线试飞）。视觉功能在本机运行 ONNX 模型检测野生动物、人员或烟雾（标注为实验性），另有助手、语音、RTMP 推流与只读网页面板。2.3.0 版本未经实飞验证，硬件兼容表标注了各链路的测试状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 视频、遥测、照片与录制同屏显示，飞行数据回放共享同一时钟
- 离线地图下载、航线规划与双层对比
- 内置 3D 飞行模拟器，支持键盘、手柄与 Legion Go 操作
- 本机运行 ONNX 模型检测野生动物、人员或烟雾（实验性）

## 适用场景

- 在没有无人机的情况下用模拟器练习飞行
- 野外飞行时离线查看地图并录制回放飞行
- 在本机运行视觉模型检测烟雾或人员
- 连接 DJI Neo / Betaflight / MAVLink / ExpressLRS 设备查看遥测

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: **An open-source drone ground station for Windows PCs, handhelds and Apple Silicon Macs.**
> L11: Cometa shows the drone's video and telemetry (height, speed, battery, position) on one screen, records the flight a
> L26: - **Vision.** Run ONNX models on your computer to spot wildlife, people or smoke. Experimental. Vision guide (Spani

## 星数曲线

```mermaid
xychart-beta
    title "josete734/cometa 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 10 --> 21
    line [11, 13, 14, 16, 18, 19, 20, 20]
```

2026-12-16 11 → 2026-12-31 20（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d23948cc2473` · [字段定义](../../DATASET.md)*
