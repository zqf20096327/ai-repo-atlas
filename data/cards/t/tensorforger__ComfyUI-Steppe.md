# tensorforger/ComfyUI-Steppe

⭐ 166 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/tensorforger/ComfyUI-Steppe) · 个人维护

**ComfyUI 潜空间生成式放大节点：图像视频 2×/4× 放大与帧率翻倍**

面向 ComfyUI 用户的潜空间放大器：在 Wan 2.1 / FLUX.2 / Qwen-Image 等模型的 VAE 潜空间上直接运行小型生成模型，输出放大后的 latent 并由 VAE 直接解码，无需二次采样或 hires fix。支持图像/视频 2x 分辨率、视频 2x 帧率（潜空间插帧）、单步约 45ms、hff 锐度控制、链式放大到 4x。安装走 ComfyUI-Manager、comfy CLI 或手动 git clone；另提供不依赖 ComfyUI 的纯 PyTorch Python 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单步放大并直接由 VAE 解码，无需第二次采样
- 支持 Wan 2.1 VAE 与 FLUX.2 VAE 两族模型（含 Qwen-Image、Krea 2、MOSS-Image 等）
- 视频 2x 分辨率与 2x 帧率单次完成
- 节点首次使用时自动从 Hugging Face 下载模型

## 适用场景

- 给 Wan 2.1 生成的视频做 2x 分辨率和 2x 帧率放大
- 把 ComfyUI 出图链式放大到 3840x5120
- 在不装 ComfyUI 的 Python 项目里调用放大模型

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: **Steppe** is a family of *generative latent upscalers*: small generative models trained only for upscaling, which
> L73: |**Steppe Upscale Latent**|Upscales a `LATENT`: `spatial` 2x resolution, `temporal` 2x frame rate (Wan 2.1), `hff`,
> L77: Basic graph: `KSampler → Steppe Upscale Latent → VAE Decode`. Images and videos use the same node.

## 星数曲线

```mermaid
xychart-beta
    title "tensorforger/ComfyUI-Steppe 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 181
    line [9, 19, 29, 43, 45, 106, 129, 152, 161, 166]
```

2026-11-23 9 → 2026-12-05 166（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `16cb10d13566` · [字段定义](../../DATASET.md)*
