# tensorforger/ComfyUI-Steppe

⭐ 173 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/tensorforger/ComfyUI-Steppe) · 组织维护

**给 ComfyUI 用户提供生成式潜空间 2×/4× 图像视频上采样节点**

ComfyUI 自定义节点集，提供 Steppe 系列生成式潜空间上采样模型：在 Wan 2.1 / Qwen-Image 与 FLUX.2 两种 VAE 的潜空间上一步完成 2× 分辨率放大、视频 2× 帧率插帧，放大后的潜变量直接由 VAE 解码，无需对基础模型二次采样。模型按 VAE 分家族训练，节点首次使用时自动从 Hugging Face 下载；支持 hff 锐度控制、分块/分带低显存运行及 torch.compile 加速。可通过 ComfyUI-Manager、comfy CLI 或手动安装，另有不依赖 ComfyUI 的纯 PyTorch Python 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一步潜空间上采样，放大潜变量直接由 VAE 解码，无需二次采样
- 视频 2× 分辨率与 2× 帧率插帧可单次完成
- 按行带与帧块运行以降低显存，6-8 GB GPU 可用
- 实验性潜空间翻译：MiniMax-H3-Image → FLUX.2 VAE

## 适用场景

- 放大 Wan 2.1 / Qwen-Image / FLUX.2 生成的图像和视频
- 为生成的视频做 2× 帧率插帧
- 低显存环境下放大到 4096 px 以上输出
- 在不装 ComfyUI 的情况下用 Python 包调用上采样模型

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L29: **Steppe** is a family of *generative latent upscalers*: small generative models trained only for upscaling, which
> L76: - **ComfyUI-Manager:** search for "Steppe" and install.
> L112: |**Steppe Upscale Latent**|Upscales a `LATENT`: `spatial` 2x resolution, `temporal` 2x frame rate (Wan 2.1), `hff`

## 星数曲线

```mermaid
xychart-beta
    title "tensorforger/ComfyUI-Steppe 星数(近 13 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 189
    line [9, 19, 29, 43, 45, 106, 129, 152, 161, 166, 169, 173, 173]
```

2026-11-23 9 → 2026-12-08 173（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b7fb13133c46` · [字段定义](../../DATASET.md)*
