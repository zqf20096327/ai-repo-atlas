# ChensirJ/FaceFusionAndroid

⭐ 12 · Kotlin · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/ChensirJ/FaceFusionAndroid) · 个人维护 · 中文 README

**安卓用户：纯离线照片视频换脸工具，端侧推理不上传**

基于 Kotlin + Jetpack Compose 的 Android 换脸应用：内置 HyperSwap 1A 256 换脸模型、YuNet 人脸关键点检测与 ArcFace 身份特征提取，支持照片与视频处理，视频含时序关键点防抖与硬件编解码导出。推理经 ONNX Runtime QNN 后端在骁龙 NPU/GPU/CPU 上运行，适配 Android 8.0+ arm64 设备。集成 Marqo NSFW 模型做端侧拦截，全程不上传照片视频。仓库不含模型权重，需自行获取 4 个 ONNX 文件并本地编译 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 照片与视频全离线换脸，端侧推理零云端上传
- ONNX Runtime QNN 后端，可在 NPU/GPU/CPU 间切换
- 内置本地离线 NSFW 安全拦截模型
- 支持 APK 内置模型或手机端文件导入两种模型加载方式

## 适用场景

- 在安卓手机上离线处理自己照片的换脸效果
- 处理视频换脸并直接导出到相册
- 需要隐私敏感、不上传素材的本地图像处理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: > **纯本地离线 Android 照片 & 视频换脸工具（Kotlin + Jetpack Compose + ONNX Runtime QNN）**，支持高通骁龙 NPU / GPU / CPU 硬件加速，零云端上传、内置本地离
> L13: - **🖼️ 照片 & 🎬 视频全离线换脸**
> L18:  - 集成 `onnxruntime-android-qnn:1.29.0`，右上角支持切换 **QNN NPU / GPU / CPU** 推理后端

## 星数曲线

```mermaid
xychart-beta
    title "ChensirJ/FaceFusionAndroid 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3 --> 13
    line [4, 5, 6, 7, 8, 9, 10, 11, 12]
```

2026-12-13 4 → 2026-12-30 12（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `eafc1f2e3875` · [字段定义](../../DATASET.md)*
