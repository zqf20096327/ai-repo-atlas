# KegangWangCCNU/FacePhys-Demo

⭐ 66 · JavaScript · NOASSERTION · 推送 2026-11-23 · [GitHub](https://github.com/KegangWangCCNU/FacePhys-Demo) · [官网](https://kegangwangccnu.github.io/FacePhys-Demo/) · 个人维护

**浏览器端摄像头 rPPG 实时心率监测 Web 应用**

FacePhys Demo 是运行于浏览器的远程光电容积描记（rPPG）监测应用，通过普通摄像头读取面部视频，使用状态空间模型（SSM）在本地推理心率与心率变异性。推理基于 LiteRT 与 WebAssembly 在设备端完成，无需上传视频数据，加载后可离线运行；模型约 4MB，延迟约 5ms。以 PWA 形式分发，桌面 Chrome/Edge 与移动端均可安装为独立应用，界面采用 Windows 95/98 风格。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内本地推理（LiteRT + WebAssembly），视频数据不上传服务器
- 状态空间模型建模心律动力学，处理不规则采样
- 多线程 Web Workers 架构维持 UI 响应
- 实时展示注意力热图、3D 状态轨迹与 BVP/PSD 波形

## 适用场景

- 用普通摄像头在浏览器中实时测量心率与 HRV
- 需要数据不出设备的本地生理信号监测
- 移动端以 PWA 方式安装后离线使用

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L15: FacePhys Demo is a browser-based remote photoplethysmography (rPPG) monitor. It uses State Space Models (SSMs) to e
> L17: The application runs inference locally using LiteRT and WebAssembly. It is designed for edge environments, offering
> L21: * **Zero Data Upload:** All inference occurs on-device.

## 星数曲线

```mermaid
xychart-beta
    title "KegangWangCCNU/FacePhys-Demo 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-11-20", "2026-11-26", "2026-12-06"]
    y-axis "stars" 62 --> 67
    line [63, 64, 65, 66, 66]
```

2026-11-06 63 → 2026-12-06 66（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c18ae6cced20` · [字段定义](../../DATASET.md)*
