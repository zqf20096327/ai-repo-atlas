# iiinno/YARIMASUNE

⭐ 4 · Zig · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/iiinno/YARIMASUNE) · [官网](https://iiinno.github.io/YARIMASUNE/) · 个人维护

**在消费级 GPU 上运行 ZONOS3-Small 语音合成模型的推理引擎**

为 Zyphra 的 ZONOS3-Small 文本转语音模型（61B MoE，3.9B 激活参数，44.1 kHz）提供推理引擎，官方运行时要求 H100 GPU（40–73 GiB 显存），本仓库提供两套独立引擎：python/ 基于 PyTorch 与 Triton，使用自定义 NVFP4 MoE 内核在 NVIDIA 消费级 GPU（2×T4、L4、RTX 24GB、A100）上运行；zig/ 基于 Zig 与 GLSL，运行于 x86-64 Linux CPU（AVX2+FMA）及可选 Vulkan 1.2 GPU，无需 PyTorch 或 ONNX Runtime。README 附实测吞吐与精度数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- python 引擎：NVFP4 MoE 自定义内核 + 双 T4 流水线 + 非均匀专家剪枝
- zig 引擎：无 PyTorch/ONNX Runtime 依赖，支持 CPU（AVX2+FMA）与 Vulkan 1.2 GPU
- README 附真实硬件实测数据（RTF、内核加速比、波形 SNR）
- 官方实现针对 H100，本引擎目标硬件为消费级 GPU/CPU

## 适用场景

- 在没有 H100 的消费级 NVIDIA GPU 上运行 ZONOS3-Small 语音合成
- 通过 Vulkan 在无 CUDA 环境的 x86-64 Linux 上生成语音
- 对 61B MoE TTS 模型做量化推理实验

## 场景标签

`语音合成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3: Fast inference engines for the text-to-speech model ZONOS3-Small. The official runtime targets H100 GPUs (40–73 GiB 
> L13: |`python/`|NVIDIA GPUs (2× Tesla T4, L4, RTX 24 GB, A100)|PyTorch, Triton|Custom NVFP4 MoE kernels (`dp4a` on `sm_7
> L14: |`zig/`|x86-64 Linux CPU (AVX2 + FMA) and optional Vulkan 1.2 GPU|Zig, GLSL|No PyTorch or ONNX Runtime required; 8-

## 星数曲线

```mermaid
xychart-beta
    title "iiinno/YARIMASUNE 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-31 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8d50de8c487f` · [字段定义](../../DATASET.md)*
