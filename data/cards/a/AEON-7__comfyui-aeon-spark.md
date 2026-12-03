# AEON-7/comfyui-aeon-spark

⭐ 93 · Shell · 推送 2026-11-13 · [GitHub](https://github.com/AEON-7/comfyui-aeon-spark) · [官网](https://ghcr.io/aeon-7/comfyui-aeon-spark) · 个人维护

**为 NVIDIA DGX Spark 打包的 ComfyUI 图像/视频/音乐生成运行环境**

面向 NVIDIA DGX Spark（GB10/Blackwell/sm_121a）的 ComfyUI 发行镜像，通过 Docker Compose 部署。内置 CUDA 13.0.2 + PyTorch cu130 ARM64、针对 sm_121a 编译的 SageAttention v3、CUTLASS NVFP4 GEMM 加速路径，以及 14 个自定义节点包；Flux 2 Dev、LTX 2.3 22B、ACE-Step v1.5 XL Turbo 等模型以 BF16 预置清单形式在首启时经用户自己的 HF_TOKEN 下载（约 285 GB），镜像本身不分发权重。提供 latest（自动下载）与 slim（UI 内自选模型）两种 tag、交互式 setup.sh 与增量 sync.sh。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 sm_121a 从源码编译的 SageAttention v3 与 CUTLASS NVFP4 加速 GEMM
- latest/slim 双镜像 tag：自动下载权重 vs UI 内按需安装
- 交互式 setup.sh 与幂等 sync.sh（仅拉取增量，保留已装节点与工作流）
- 内置 14 个自定义节点包与预加载默认工作流

## 适用场景

- 在 DGX Spark 上一键部署图像/视频/音乐生成工作流
- 用 slim 模式自行挑选要下载的模型以控制许可授权
- 已部署后用 sync.sh 增量更新工作流与模型清单

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: > Bleeding-edge ComfyUI distribution **purpose-built for the NVIDIA DGX
> L44: When prompted: paste the HF token from Step 1. Choose `:latest` (default) for auto-download. The script writes `.en
> L106: **▶ QuickStart** · **Why DGX Spark** · **Hardware Compatibility** · **What's Bundled** · **Optimization Story** · 

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/comfyui-aeon-spark 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-23", "2026-11-30", "2026-12-03"]
    y-axis "stars" 86 --> 94
    line [88, 89, 87, 89, 90, 92, 93, 93]
```

2026-10-31 88 → 2026-12-03 93（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `cff55e9e315b` · [字段定义](../../DATASET.md)*
