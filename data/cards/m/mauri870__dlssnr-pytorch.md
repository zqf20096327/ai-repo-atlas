# mauri870/dlssnr-pytorch

⭐ 13 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/mauri870/dlssnr-pytorch) · 个人维护

**PyTorch 复现 NVIDIA DLSS 5 神经渲染网络的参考实现**

从 NVIDIA 随 DLSS 5/NGX 分发的 nvngx_dlssnr.dll 中读取网络权重（不加载、不运行该库），在 PyTorch 中重建 DLSS-NR 网络，对同一输入帧生成与 NVIDIA 输出一致的增强帧（约 45–49 dB PSNR），并提供 verify 子命令按 PSNR/SSIM/编辑相关性核验。安装用 uv，按硬件选择 ROCm/CUDA/CPU 三种 PyTorch 构建之一；ROCm 路径含 Triton 内核加速。明确声明为复现用参考实现而非追求速度，另可选运行 DLSSNR-AMD 的 int4 混合网络。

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

- 从 nvngx_dlssnr.dll 提取权重为 safetensors（约 141 MB）
- 输出与 NVIDIA 官方库结果一致到约 45–49 dB PSNR
- 支持 ROCm（Triton 内核）、CUDA、CPU 三种 PyTorch 构建
- 可运行轻量版网络（约 24% 更少参数）与 DLSSNR-AMD 的 int4 混合网络

## 适用场景

- 对任意尺寸帧运行 DLSS-NR 网络生成增强图像
- 用 verify 子命令将输出与 NVIDIA 参考图逐项比对
- 研究该网络的层结构、打包与舍入行为

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: NVIDIA's DLSS 5 neural rendering network ("DLSS-NR") in PyTorch.
> L7: The network takes a colour frame and the library's conditioning controls and returns the enhanced frame, reproducing
> L34: reference implementation in PyTorch, written to reproduce NVIDIA's output, not to be fast. A dedicated Vulkan port,

## 星数曲线

```mermaid
xychart-beta
    title "mauri870/dlssnr-pytorch 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-24", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-04 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `016465864620` · [字段定义](../../DATASET.md)*
