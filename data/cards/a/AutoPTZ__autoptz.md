# AutoPTZ/autoptz

⭐ 124 · Python · AGPL-3.0 · 推送 2026-11-26 · [GitHub](https://github.com/AutoPTZ/autoptz) · 组织维护

**为任意 PTZ 摄像头提供人物检测与自动跟随的桌面应用**

跨平台桌面应用（Qt Widgets / PySide6），每路摄像头运行独立的检测→跟踪→重识别→姿态→瞄准→云台驱动流水线，生成 pan/tilt/zoom 指令使 PTZ 摄像头保持框住选定的目标人物。点击画面中的人物即锁定目标，可通过人脸识别与外观 ReID 在遮挡后重新绑定身份；云台控制采用运动预测、one-euro 平滑与 PD+速度前馈。模型缺失时降级保留实时预览。提供源码运行与 macOS/Windows/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多摄像头并行：每路独立 worker，跨摄像头状态互不影响
- 身份门控跟踪：可选人脸识别+外观 ReID 在遮挡后重新绑定目标
- ONNX Runtime 多加速后端：CoreML、TensorRT/CUDA、DirectML、OpenVINO、CPU
- PTZ 后端覆盖 VISCA over USB/IP、ONVIF 与 NDI，支持应用内更新

## 适用场景

- 让 PTZ 摄像头自动跟随拍摄演讲者或主持人
- 多机位直播中锁定并稳定跟踪目标人物
- 通过 VISCA/ONVIF/NDI 控制现有云台设备的场景

## 场景标签

`人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: AutoPTZ is a cross-platform desktop app (native Qt Widgets / PySide6) that runs
> L10: a real-time vision pipeline per camera — **detect → track → re-identify → pose →
> L26:  (Apple CoreML, NVIDIA TensorRT/CUDA, Windows DirectML, Intel OpenVINO, CPU)

## 星数曲线

```mermaid
xychart-beta
    title "AutoPTZ/autoptz 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2027-01-02"]
    y-axis "stars" 121 --> 125
    line [122, 123, 124, 124]
```

2026-12-04 122 → 2027-01-02 124（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6a7d2b913bf7` · [字段定义](../../DATASET.md)*
