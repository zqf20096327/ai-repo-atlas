# lazyand/lanchong-retouch

⭐ 3 · Kotlin · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/lazyand/lanchong-retouch) · 个人维护 · 中文 README

**Android 端侧离线 AI 修图：智能构图裁剪+调色，照片不出设备**

面向 Android 用户的本地修图应用：选照片后经三个端侧模型接力完成构图裁剪（FrameLite）、调色（VeraRetouch）与分析说明生成（OPUS-MT），全程本地推理、不联网上传，联网仅用于主动下载模型权重。提供自动/风格/参数三档调色模式、38 个参数滑杆、RAW 全尺寸显影与导出。工程上以 MNN/llama.cpp/ONNX Runtime 三套引擎经 C++/JNI 调度，约 1.9GB 权重轮流加载；权重需在设置中自行导入或下载，安装需 arm64 Android。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三模型接力流水线：FrameLite 构图→VeraRetouch 调色→OPUS-MT 分析说明
- 纯离线本地推理，照片不出手机；支持 RAW 全尺寸显影导出
- MNN / llama.cpp / ONNX Runtime 多运行时经 C++/JNI 统一调度
- 调色渲染器烘焙为 LUT，精度 17³/33³/65³ 可调

## 适用场景

- 不把照片上传云端的本地修图与调色
- 相机 RAW 文件在手机上全尺寸显影调色导出
- 需要可读的调色决策说明（改了什么、为什么）
- 从源码研究端侧多推理引擎集成方案

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **端侧 AI 调色，照片不出手机。**
> L28: 照片 → FrameLite 0.8B 智能构图 → VeraRetouch 0.5B 调色 → OPUS-MT 分析说明 → 结果
> L66: - **多运行时集成**：MNN / llama.cpp / ONNX Runtime 三套推理引擎并存，经 C++/JNI

## 星数曲线

```mermaid
xychart-beta
    title "lazyand/lanchong-retouch 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5504d523b371` · [字段定义](../../DATASET.md)*
