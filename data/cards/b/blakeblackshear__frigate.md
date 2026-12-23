# blakeblackshear/frigate

⭐ 38,846 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/blakeblackshear/frigate) · [官网](https://frigate.video) · 组织维护 · 中文 README

**本地实时目标检测的 IP 摄像头 NVR**

面向 Home Assistant 的完全本地化 NVR，使用 OpenCV 与 TensorFlow 对 IP 摄像头画面做实时目标检测，无需将视频上传云端。通过自定义组件与 Home Assistant 集成，以低开销运动检测决定何时何地运行目标检测，经 MQTT 与其他系统通信。支持基于检测对象的录像保留策略、24/7 录像、RTSP 转流及 WebRTC/MSE 低延迟实时查看。文档注明建议使用 GPU 或 AI 加速器以获得更好效果。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.4 天,年发版 8,411 位贡献者
- 涨星:近 1 天 **+55**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据

## 能力要点

- 本地运行 TensorFlow 实时目标检测
- 与 Home Assistant 通过自定义组件紧密集成
- MQTT 通信，便于接入其他系统
- RTSP 转流与 WebRTC/MSE 低延迟实时查看

## 适用场景

- 为 Home Assistant 智能家庭添加摄像头目标检测
- 本地录像并按检测对象设置保留策略
- 多摄像头实时查看与回放检索

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L13: A complete and local NVR designed for Home Assistant with AI object detection. Uses OpenCV and Tensorflow to perfor
> L15: Use of a GPU or AI accelerator is highly recommended. AI accelerators will outperform even the best CPUs with very 

## 星数曲线

```mermaid
xychart-beta
    title "blakeblackshear/frigate 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 37742 --> 38946
    line [37842, 37886, 37924, 37947, 37978, 37999, 38042, 38086, 38135, 38187, 38221, 38247, 38274, 38311, 38393, 38471, 38515, 38548, 38574, 38619, 38648, 38701, 38734, 38749, 38780, 38822, 38846]
```

2026-11-24 37,842 → 2026-12-23 38,846（+1,004）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-18 · 置信度 high · 依据 README sha `14bee4f8be37` · [字段定义](../../DATASET.md)*
