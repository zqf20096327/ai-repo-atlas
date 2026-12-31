# cnadler86/mp_esp_dl_models

⭐ 16 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/cnadler86/mp_esp_dl_models) · 个人维护

**给 MicroPython/ESP32 开发者的端侧视觉模型绑定库**

ESP-DL v3.3.18 的 MicroPython 绑定，运行在 MicroPython v1.29.0 与 ESP-IDF v5.5.4 之上，提供 13 个模型类：人脸检测/识别、行人/猫/狗/手部检测、手势识别、COCO 80 类目标检测、姿态估计、ImageNet 分类、颜色/运动检测及二维码读取。模型可从 MicroPython VFS/LittleFS 加载，配套 Docker 构建脚本（bash 与 PowerShell）、16 MB 分区表、模型烧写工具与浏览器摄像头示例页，并给出 Freenove ESP32-S3 CAM 上的加载与推理耗时实测表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个模型类覆盖检测/识别/分类/姿态/二维码
- 模型经 MicroPython VFS/LittleFS 从固件分区加载
- 提供 Docker 构建脚本与模型烧写工具（flash_models_littlefs.py）
- 内置 AP + MJPEG 网页前端，带检测框叠加与阈值滑块

## 适用场景

- 在 ESP32-S3 摄像头板上做人脸检测与识别
- 用 MicroPython 调用 COCO 目标检测或手势识别
- 低功耗设备上的二维码与颜色/运动检测

## 场景标签

`人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L16: ## Available Models (13 total)
> L22: |`FaceDetector`|`MP_DL_FACE_DETECTOR_ENABLED`|MSRMNP (`0.18 MB`) / ESPDet (`0.46 MB`)|Faces + 5 facial landmarks (M
> L3: MicroPython bindings for **ESP-DL v3.3.18** running on **MicroPython v1.29.0** and **ESP-IDF v5.5.4**, with **MicroP

## 星数曲线

```mermaid
xychart-beta
    title "cnadler86/mp_esp_dl_models 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-30 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4b6c889aaab3` · [字段定义](../../DATASET.md)*
