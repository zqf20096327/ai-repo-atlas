# QwenLM/Qwen-Image-2.1

⭐ 2,402 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/QwenLM/Qwen-Image-2.1) · 组织维护

**通义开源的文生图与图像编辑统一模型（7B 视觉生成组件）**

Qwen 系列的统一文生图与图像编辑模型，视觉生成组件 7B 参数、32 层单流 DiT。支持从文本生成常规或透明（RGBA）图像、最多 10 张参考图的多主体合成编辑、圆形/涂鸦/掩码指定局部编辑，原生支持 2K 分辨率与多种宽高比。通过 Diffusers 的 QwenImage21Pipeline 运行，另有 8 步去噪的 Turbo 版本；vLLM-Omni、SGLang、LightX2V、ComfyUI、Intel OpenVINO 提供推理支持；附基于 Qwen3.5-VL 9B 的提示词改写模型与代码，并可在阿里云 Model Studio 调用 Pro/Turbo 托管 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文生图与图像编辑统一模型，原生生成透明 RGBA 图像
- 最多 10 张参考图的多主体合成与局部编辑
- Turbo 版本 8 步去噪生成与编辑
- Diffusers/ComfyUI/vLLM-Omni/SGLang 多种运行路径

## 适用场景

- 从文本描述生成插画、肖像、全景图与文字排版图像
- 用多张参考图合成群像或穿搭效果图
- 对照片做去物、换发色、换装等局部编辑
- 提取照片主体并生成透明背景素材

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: We are excited to open-source **Qwen-Image-2.1**, a unified text-to-image generation and image editing model in the
> L15: - **Native Transparency, Unified Creation and Editing** — Generate regular or transparent (RGBA) images from text, 
> L16: - **Versatile Editing** — Support up to **10 reference images**, specify local edits via circles, painted annotatio

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/Qwen-Image-2.1 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2258 --> 2406
    line [2270, 2277, 2281, 2284, 2283, 2288, 2289, 2299, 2308, 2313, 2316, 2321, 2325, 2330, 2337, 2342, 2347, 2349, 2356, 2360, 2371, 2375, 2378, 2384, 2386, 2390, 2394]
```

2026-11-25 2,270 → 2026-12-24 2,394（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `73db73caffd3` · [字段定义](../../DATASET.md)*
