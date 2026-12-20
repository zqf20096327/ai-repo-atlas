# premantchaudhari/deltacanvas-vae

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/premantchaudhari/deltacanvas-vae) · 个人维护

**Wan 2.1/2.2 视频生成 VAE 的免训练稀疏解码加速器**

面向 Wan 2.1（16-ch）与 Wan 2.2 TI2V-5B（48-ch）AutoencoderKLWan 的免训练 block-sparse 3D 因果卷积 VAE 解码器，提供两种零重训练模式：时序 Delta 模式加速 T2V/I2V 解码，掩码编辑模式仅解码被编辑区域及 32px 感受野光环，用于唇同步、视频修补、AI 配音与 Wan-VACE。基于原始权重与融合 Triton 内核，pip 安装，附带 ComfyUI 自定义节点与 vLLM-Omni 适配器（均标注实验性）。CPU 或 use_tiling=True 时回退到原始 _decode。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两种零重训练模式使用原始权重与融合 Triton 内核
- 时序模式在 24 GB GPU 上以 12.6–15.4 GB VRAM 运行 720p 解码
- 掩码编辑模式仅解码编辑区域，支持逐 chunk 移动掩码
- 提供 ComfyUI 节点与 vLLM-Omni 快速路径适配器

## 适用场景

- 加速 Wan 模型视频生成的 VAE 解码阶段
- 对生成视频做局部编辑（唇同步/修补）时只解码掩码区域
- 在 24 GB 显存的 GPU 上运行 720p 视频解码
- 在 ComfyUI 工作流中替换 VAE Decode 节点

## 场景标签

`视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: **Training-free, block-sparse 3D Causal Conv VAE decoder for Wan 2.1 (16-ch) and Wan 2.2 TI2V-5B (48-ch) (`Autoencod
> L7: DeltaCanvas-VAE ships two unified, zero-retraining modes using exact stock weights and fused Triton kernels:
> L97: - **Tested scope:** Verified on `batch_size=1`, BF16, CUDA + Triton, and resolutions divisible by 32 px (`480×832`,

## 星数曲线

```mermaid
xychart-beta
    title "premantchaudhari/deltacanvas-vae 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-20"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-17 4 → 2026-12-20 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0f6413039fa1` · [字段定义](../../DATASET.md)*
