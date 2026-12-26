# Tencent/ncnn

⭐ 24,247 · C++ · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Tencent/ncnn) · 组织维护 · 中文 README

**面向移动/嵌入式/桌面部署的神经网络推理框架**

ncnn 是一个针对移动端、嵌入式和桌面端部署优化的神经网络推理框架，纯 C++ 实现，无第三方运行时依赖，支持 CPU（ARM NEON、多核调度）与 Vulkan GPU 后端。提供 pnnx 工具将 PyTorch、ONNX、Caffe 模型转换为 ncnn 格式，支持 fp16/int8 量化推理。已在腾讯 QQ、微信等多款应用中使用；覆盖分类、检测、分割、OCR、语音识别等模型类型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 2,374 位贡献者
- 涨星:近 1 天 **+6**(自 20261016 起算)
- 安装:pypi 包 `pnnx` 月下载 85,389
- 平台:WINDOWS / MACOS / LINUX / ANDROID / IOS · 协议:—

## 能力要点

- 无第三方运行时依赖，纯 C++ 实现并提供 C API 与 Python 绑定
- CPU 优化（ARM NEON、多核调度）与 Vulkan GPU 加速
- pnnx 工具转换 PyTorch/ONNX/Caffe 模型，支持 int8 量化推理
- 支持 Android、iOS、WebAssembly、HarmonyOS 等多平台构建

## 适用场景

- 在手机和边缘设备上部署检测、分类、分割等视觉模型
- 将 PyTorch/ONNX 模型转换为移动端可运行的 ncnn 格式
- 在无第三方依赖要求的环境中做本地推理部署

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L9: ncnn is a high-performance neural network inference framework optimized for mobile, embedded, and desktop deployment
> L10: It has no third-party runtime dependencies, runs across CPU and Vulkan GPU backends, and provides tools such as pnn
> L15: ncnn 无第三方运行时依赖，支持 CPU 和 Vulkan GPU 后端，并提供 pnnx 等工具将 PyTorch、ONNX 和 Caffe 模型转换为 ncnn 模型。

## 星数曲线

```mermaid
xychart-beta
    title "Tencent/ncnn 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 24088 --> 24261
    line [24102, 24109, 24110, 24113, 24122, 24143, 24152, 24153, 24158, 24160, 24166, 24177, 24181, 24186, 24188, 24190, 24197, 24199, 24208, 24212, 24215, 24220, 24226, 24233, 24234, 24236, 24247]
```

2026-11-27 24,102 → 2026-12-26 24,247（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `04d3ae2014f7` · [字段定义](../../DATASET.md)*
