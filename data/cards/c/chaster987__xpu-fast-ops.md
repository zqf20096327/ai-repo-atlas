# chaster987/xpu-fast-ops

⭐ 5 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/chaster987/xpu-fast-ops) · 个人维护

**为 Intel Arc GPU 提供 INT8/SageAttention 推理内核加速**

面向 Intel Arc GPU（Xe2/Xe3）的 SYCL 2020 + oneDNN + Triton-XPU 算子与推理栈，提供 INT8 ConvRot GEMM、Per-Block INT8 SageAttention、在线 LoRA 与 32 GB UMA 内存工程，可作为 ComfyUI/comfy-kitchen 的 XPU 后端，也可独立运行 MOSS-Image 5B 与 Krea 2 12B 生成脚本。README 给出 Windows 11 下的构建脚本、激活脚本、权重下载与测试命令，需在 PyTorch XPU 环境中运行，SYCL 扩展需本地编译生成 .pyd。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 SYCL 2020 融合内核与 oneDNN W8A8 INT8 ConvRot GEMM
- Triton-XPU Per-Block INT8 SageAttention
- ConvRot 在线 LoRA（骨干权重不变、BF16 上投影累加）
- 以 ComfyUI/comfy-kitchen 后端或独立脚本两种方式运行

## 适用场景

- 在 Intel Arc 集成/独显上用 ComfyUI 加速 DiT 图像生成
- 本地运行 MOSS-Image 5B、Krea 2 12B 文生图
- 对 XPU 后端做 INT8 精度与性能 A/B 测试

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3: **Open-source native SYCL 2020 + Intel oneDNN + Triton-XPU operator and inference stack for quantized DiT & VLM mode
> L5: `xpu-fast-ops` closes a critical systems gap in the PyTorch XPU / ComfyUI ecosystem: bringing near-roofline **INT8 C
> L39: - **Drop-In ComfyUI / `comfy-kitchen` Backend**: Covers **100% of `comfy-kitchen`'s 5 `input_act` modes** (`none`, 

## 星数曲线

```mermaid
xychart-beta
    title "chaster987/xpu-fast-ops 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-28 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `30f8f355ade8` · [字段定义](../../DATASET.md)*
