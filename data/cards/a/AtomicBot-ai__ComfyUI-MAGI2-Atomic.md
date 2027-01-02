# AtomicBot-ai/ComfyUI-MAGI2-Atomic

⭐ 16 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic) · 组织维护

**在 ComfyUI 中单卡本地运行 MAGI-2 482B 视频+立体声生成**

ComfyUI 自定义节点，为量化 MAGI-2 482B 模型提供原生 CUDA 采样器，从 RAM 与 NVMe 流式读取权重以降低显存占用。支持 Q2 E8P / Q3 W3A8 / Q4 W4A8 三种量化格式，生成 5.2 秒 12.5 fps 视频（640×352）并带 44.1 kHz 立体声音频。以 Linux x86-64 预编译包或源码构建方式安装，需 CUDA 12.8、PyTorch 2.11.0+cu128 与约 234 GB 权重存储。仅限 MAGI Model Community License 下的非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 CUDA 采样器，按专家分组在 INT8 Tensor Cores 上处理 MoE 权重
- RAM 与 NVMe 权重 offload，支持 12 GB 显存 GPU 运行
- 支持 Q2 E8P、Q3 W3A8、Q4 W4A8 三种量化权重格式
- 生成带 44.1 kHz 立体声音频的视频剪辑

## 适用场景

- 在单张消费级 NVIDIA GPU 上本地生成 MAGI-2 视频
- 在 12 GB 显存的 RTX 5070 上跑单片段工作流
- 在 RTX 5090 上批量生成四个视频并导出 MP4

## 场景标签

`视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3: # Run MAGI-2 482B locally in ComfyUI on a single NVIDIA GPU
> L5: **ComfyUI-MAGI2-Atomic** streams quantized weights from RAM and NVMe. We ran the same Linux CUDA build on each GPU s
> L95: - The denoiser runs as a native process. The ComfyUI nodes handle text encoding, orchestration, decoding and export

## 星数曲线

```mermaid
xychart-beta
    title "AtomicBot-ai/ComfyUI-MAGI2-Atomic 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 13
    line [4, 12, 12]
```

2026-12-31 4 → 2027-01-02 12（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `af7981afb937` · [字段定义](../../DATASET.md)*
