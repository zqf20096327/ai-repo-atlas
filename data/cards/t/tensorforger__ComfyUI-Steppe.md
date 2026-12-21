# tensorforger/ComfyUI-Steppe

⭐ 229 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/tensorforger/ComfyUI-Steppe) · 组织维护

**ComfyUI 潜空间放大节点：图像视频 2x/4x 上采样与倍帧**

面向 ComfyUI 用户的一组自定义节点：在 Wan 2.1、FLUX.2、MiniMax-H3 等生成模型的 VAE 潜空间上运行专门训练的放大模型，一步完成图像/视频 2x 分辨率、2x 帧率或两者兼得，放大后的潜向量直接由 VAE 解码，无需第二次采样或 hires fix。模型按 VAE 家族区分，节点首次使用时自动下载权重；提供 hff 锐度控制、VRAM tiling 策略与实验性跨 VAE 潜向量翻译器。节点 MIT 许可，部分翻译器模型遵循 MiniMax 社区许可。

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

- 一步潜空间放大，解码直接由 VAE 完成，无第二次采样
- 支持图像 2x 分辨率、视频 2x 帧率及两者组合，可链式到 4x
- h3_tiling 自动按可用 VRAM 规划显存/内存使用
- 实验性潜向量翻译器：H3-Image 潜向量转 FLUX.2 潜向量

## 适用场景

- 把 Wan 2.1 生成的视频放大到更高分辨率和帧率
- Krea 2 / MOSS-Image 出图后链式放大到 4x 输出
- 低显存环境下用 tiled 模式完成大尺寸放大

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L21: **Steppe** is a family of *generative latent upscalers*: small generative models trained only for upscaling, which
> L22: run directly on VAE latents. The upscaled latent is **decoded straight by the VAE**: no second sampling pass of the
> L29: - Works with Wan 2.1, FLUX.2 and MiniMax-H3 video latents (see Supported models), all in the same loader and upscal

## 星数曲线

```mermaid
xychart-beta
    title "tensorforger/ComfyUI-Steppe 星数(近 21 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 0 --> 251
    line [9, 19, 29, 43, 45, 106, 129, 152, 161, 166, 169, 173, 186, 216, 219, 223, 225, 224, 227, 229, 229]
```

2026-11-23 9 → 2026-12-21 229（+220）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7e9cd246ee44` · [字段定义](../../DATASET.md)*
