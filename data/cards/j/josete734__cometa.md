# josete734/cometa

⭐ 19 · Rust · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/josete734/cometa) · [官网](https://josete734.github.io/cometa/) · 个人维护

**开源无人机地面站：实时视频、遥测、离线地图与端侧视觉**

面向 Windows 与 Apple Silicon Mac 的无人机地面站，提供驾驶舱界面整合实时视频与遥测、双路录像（纯净 MP4 与叠加仪表版）、离线地图与 Map Studio 图层对比、3D 飞行模拟器（无需无人机即可试用）以及飞行日志回放、图表、GeoJSON/PDF 导出。Vision 功能在设备端运行 ONNX 模型（模型商店提供 23 个权重，含 MegaDetector、RF-DETR、野生动物与烟雾检测等），属实验性工具。无人机兼容性以各链路分别标注测试状态，MAVLink 与 ExpressLRS 链路为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 无需无人机的离线 3D 模拟器与本地演练任务（Follow me/Watch/Scan）
- 设备端 ONNX 视觉推理，模型商店提供 12 个家族 23 个可下载权重
- 飞行日志回放：视频与遥测对齐、图表检查、GeoJSON/PDF 导出
- 支持 ENAIRE UAS 空域图层、GNSS 定位与 RTMP/RTMPS 流演练

## 适用场景

- 飞行前在模拟器中离线演练任务流程
- 连接 DJI Neo/Betaflight/MAVLink 设备查看视频与遥测
- 对航拍影像做端侧野生动物检测或树冠勾画
- 飞行后回放日志、导出报告或导入其他地图工具

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: **An open-source drone ground station for Windows PCs, handhelds and Apple Silicon Macs.**
> L38: **Vision** is an experimental tool that runs ONNX models on your device. Download a model from **F2 → Model store**

## 星数曲线

```mermaid
xychart-beta
    title "josete734/cometa 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 10 --> 20
    line [11, 13, 14, 16, 18, 19, 19]
```

2026-12-16 11 → 2026-12-26 19（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8c19bb0732c2` · [字段定义](../../DATASET.md)*
