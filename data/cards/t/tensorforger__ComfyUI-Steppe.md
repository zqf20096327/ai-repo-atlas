# tensorforger/ComfyUI-Steppe

⭐ 304 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/tensorforger/ComfyUI-Steppe) · 组织维护 · 中文 README

**ComfyUI 潜空间放大节点：图像/视频 2×/4× 放大与帧率翻倍**

以 ComfyUI 自定义节点形式提供的生成式潜空间放大器：在 Wan 2.1、Qwen-Image 等源 VAE 的潜空间中翻译到 AyVAE 格式后执行一步放大，由 VAE 直接解码，无需第二次采样；两次通过可得 4×，repeats 参数最高 8×，视频还支持帧率 2×。提供 11 个源 VAE 翻译器、RGB/RGBA（透明通道）支持、三档解码速度与 41MB–1.01GB 多规格权重，权重首次使用时从 Hugging Face 下载。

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

- 单步潜空间放大，VAE 直接解码，无需二次扩散采样
- repeats 1–10：1/2/3 次通过分别得 2×/4×/8×
- 支持 RGBA 透明编码与 11 个源 VAE 翻译路由
- 提供 Recursive 500M/100M/20M 三档权重与 High/Medium/Low 三档解码器

## 适用场景

- 在 ComfyUI 工作流中对生成图像做 2×/4× 放大
- 为 AI 生成视频同时放大分辨率并提升帧率
- 对含透明通道的 RGBA 图像进行放大并保留 alpha
- 放大生成图像中的小字文字与细节区域

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Steppe doubles image resolution in latent space. Run the generator once, upscale its final sample and decode. Two pa
> L21: Search for **Steppe** in ComfyUI-Manager or run `comfy node install steppe`. Restart ComfyUI after installing or up
> L66: ## Supported models

## 星数曲线

```mermaid
xychart-beta
    title "tensorforger/ComfyUI-Steppe 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 147 --> 317
    line [161, 166, 169, 173, 186, 216, 219, 223, 225, 224, 227, 229, 240, 250, 253, 255, 256, 257, 279, 284, 295, 303, 303]
```

2026-12-04 161 → 2027-01-02 303（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `b950c6d6fe60` · [字段定义](../../DATASET.md)*
