# tensorforger/ComfyUI-Steppe

⭐ 256 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tensorforger/ComfyUI-Steppe) · 组织维护 · 中文 README

**ComfyUI 潜空间生成式放大节点：2×/4× 图像视频与帧率提升**

面向 ComfyUI 的自定义节点集合，在生成模型的潜空间中一步完成超分辨率：对采样器最终样本做放大后直接由 VAE 解码，无需第二次扩散采样；两次级联可得 4×，另支持视频潜空间放大与帧率翻倍。2.0 版加入 AyVAE-2D 编解码器，提供 RGB/RGBA 编码、三种解码器与按源 VAE 分类的翻译模型路由表，覆盖 FLUX.1/2、Wan 2.1、Qwen-Image、SDXL、SD 1.5 等生成器。模型权重首次使用时从 Hugging Face 下载。README 提示生成细节（文字、小脸、重复纹理）可能变化，需对照原生解码检查。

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

- 潜空间一步放大，VAE 直接解码，无需二次采样
- 两次级联实现 4×，支持视频潜空间放大与 2× 帧率
- 按 VAE 分类的翻译模型路由表覆盖十余类生成器
- 提供 RGBA 透明通道编码与解码

## 适用场景

- 放大 ComfyUI 中生成的图像到 2×/4× 分辨率
- 提升生成视频的分辨率或帧率
- 从本地照片文件出发做超分放大

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Steppe doubles image resolution in latent space. Run the generator once, upscale its final sample and decode. Two pa
> L17: Search for **Steppe** in ComfyUI-Manager or run `comfy node install steppe`. Restart ComfyUI after installing or up
> L64: **Choose by VAE.** Use the VAE loaded by your generator. Models in the same row share a translator even when their 

## 星数曲线

```mermaid
xychart-beta
    title "tensorforger/ComfyUI-Steppe 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 22 --> 277
    line [43, 45, 106, 129, 152, 161, 166, 169, 173, 186, 216, 219, 223, 225, 224, 227, 229, 240, 250, 253, 255, 256]
```

2026-11-27 43 → 2026-12-26 256（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fe93d410f462` · [字段定义](../../DATASET.md)*
