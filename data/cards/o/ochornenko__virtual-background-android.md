# ochornenko/virtual-background-android

⭐ 13 · Kotlin · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/ochornenko/virtual-background-android) · 个人维护

**Android 实时虚拟背景示例应用，用 TLite 人体分割换背景**

基于 TensorFlow Lite 人体分割（selfie_segmenter.tflite）的 Android 示例应用，通过 Camera2 采集、OpenGL ES 三纹理管线渲染，将分割掩码与自定义背景纹理混合实现实时虚拟背景，掩码用 smoothstep(0.3,0.7) 软化边缘。使用 Kotlin 与 C++（NDK）实现，仓库内置四种 CPU 架构的预编译 libtensorflowlite.so；如需重编译 TFLite 库，提供基于 Docker 的 Bazel 构建脚本。适用于视频会议或直播场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TensorFlow Lite selfie_segmenter 模型实时人体分割
- OpenGL ES 三纹理管线（输入/输出/背景）混合渲染
- 内置 arm64-v8a/armeabi-v7a/x86/x86_64 预编译 libtensorflowlite.so
- 提供 Docker 化的 TFLite 库重构建脚本（pinned 版本）

## 适用场景

- 视频会议中替换摄像头背景
- 直播推流时应用自定义虚拟背景
- 参考 Android 端分割模型与 GPU 渲染集成实现

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: This project leverages `TensorFlow Lite`'s body segmentation to replace the background in real-time on `Android` dev
> L29: The `CameraVirtualBackgroundProcessor` class is responsible for processing video frames to apply a virtual backgrou

## 星数曲线

```mermaid
xychart-beta
    title "ochornenko/virtual-background-android 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `ec37ad001aec` · [字段定义](../../DATASET.md)*
