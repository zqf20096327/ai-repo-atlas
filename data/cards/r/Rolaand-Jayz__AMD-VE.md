# Rolaand-Jayz/AMD-VE

⭐ 13 · C++ · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Rolaand-Jayz/AMD-VE) · 个人维护

**面向 AMD GPU 的 Linux 视频增强/超分应用**

C++20 原生视频增强应用，围绕 AMD 技术栈（ROCm、MiGraphX、HIP、Vulkan、FFmpeg）构建，对视频执行去噪、去压缩伪影和放大等处理。提供 CLI 与可选 Qt GUI，内置流水线规划器与模型管理器；推理后端按 MiGraphX → ONNX Runtime(ROCm/HIP) → Vulkan Compute → NCNN → FFmpeg 顺序回退。目前为 v0.1.0-beta.1 实验性版本，主验证系统为 Arch Linux + RX 7900 GRE；打包版自带 ffmpeg，源码构建需 FFmpeg、ROCm/HIP、MiGraphX 等依赖，必须用显式后端开关进行 CMake 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- MiGraphX 优先的多级推理后端回退链（含 ONNX Runtime、Vulkan Compute、NCNN、FFmpeg）
- 模型管理器负责下载、编译、校验和复用模型工件
- GPU 编码支持 VAAPI 与 AMF，源准备支持裁剪/去隔行/稳像
- 捆绑定制 MiGraphX 工具链，相关优化已向上游提交 PR

## 适用场景

- 在 AMD GPU 上对旧视频进行去噪、清理与放大
- 修复低质量或受压缩损伤的存档影像素材
- 在无 NVIDIA/CUDA 依赖的 Linux 环境运行 AI 视频增强

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: AMD-VE is a native C++20 video-enhancement application for AMD GPUs. It combines ROCm, MiGraphX, HIP, Vulkan, and FF
> L113: 6. FFmpeg stays underneath the whole thing as the media spine for probing, frame flow, filters, and final encode
> L115: When `--backend auto` is used, the current backend order is:

## 星数曲线

```mermaid
xychart-beta
    title "Rolaand-Jayz/AMD-VE 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-22", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-04 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3b3d932eeb92` · [字段定义](../../DATASET.md)*
