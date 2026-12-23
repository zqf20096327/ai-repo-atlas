# Djdefrag/QualityScaler

⭐ 3,273 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Djdefrag/QualityScaler) · 个人维护

**Windows 图像/视频 AI 放大与降噪桌面应用**

基于 Python 的 Windows 应用，用 AI 对照片和视频做增强、放大与去噪。支持多 GPU、图像自动分块管理显存、放大前缩放、AI 锐化、视频磁盘/内存两种处理管线（磁盘管线支持暂停续跑）、硬件加速视频编码（nvenc/amf/qsv）。AI 引擎为 onnxruntime-directml，支持 AMD/Intel/Nvidia 的 DirectX12 GPU。处理本地运行，联网仅用于下载模型与 FFmpeg。普通用户可下载安装版，开发者可按文档从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像与视频 AI 放大、去噪、压缩伪影修复
- onnxruntime-directml 引擎，兼容任意 DirectX12 GPU（AMD/Intel/Nvidia）
- 自动图像分块管理 GPU 显存，多 GPU 支持
- 视频放大支持暂停/续跑与硬件加速编码

## 适用场景

- 放大老照片或动漫图片并降噪
- 把低分辨率视频放大到更高分辨率
- 无高端 N 卡的用户用 AMD/Intel GPU 做本地超分

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L28: QualityScaler is a Windows app powered by AI to enhance, upscale and de-noise photographs and videos.
> L115:  - [x] New AI engine powered by onnxruntime-directml (https://github.com/microsoft/onnxruntime))
> L91: |GPU|Any DirectX12 compatible GPU with ≥ 4GB VRAM|

## 星数曲线

```mermaid
xychart-beta
    title "Djdefrag/QualityScaler 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3253 --> 3274
    line [3254, 3259, 3261, 3262, 3263, 3262, 3265, 3266, 3265, 3266, 3265, 3266, 3267, 3268, 3269, 3270, 3269, 3271, 3273]
```

2026-11-24 3,254 → 2026-12-23 3,273（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `12df3473f826` · [字段定义](../../DATASET.md)*
