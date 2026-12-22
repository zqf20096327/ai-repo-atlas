# vipshop/cache-dit

⭐ 1,321 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/vipshop/cache-dit) · [官网](https://cache-dit.readthedocs.io) · 组织维护 · 中文 README

**DiT 模型的 PyTorch 原生推理引擎：缓存/量化/并行/卸载**

面向 DiT（Diffusion Transformer）流水线的 PyTorch 原生推理引擎，提供缓存运行时（V1/V2，AutoCache 默认 V2）、量化（SVDQuant W2-W8、NVFP4、FP8/FP6/FP4）、并行（Ulysses/TP/CP）、CPU offload 与注意力后端（FA-2/3、ffpa-attn、Sage-2/3）。覆盖 60+ DiT 流水线家族（150+ 变体），原生运行于 NVIDIA GPU、华为昇腾 NPU 与 AMD GPU。提供 generate/serve/convert CLI，serve 暴露 OpenAI 兼容 API，并已集成 ComfyUI；文档站点为 cache-dit.io。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一缓存运行时（V1/V2），AutoCache 默认 V2
- train-free 量化工作流：cache_dit.convert 转换后直接 serve（31G→14G）
- OpenAI 兼容 API 服务（/v1/videos、/v1/images/generations）与 generate CLI
- 支持 NVIDIA GPU、华为昇腾 NPU、AMD GPU，集成 ComfyUI

## 适用场景

- 加速 FLUX/MiniMax-H3/Qwen-Image 等 DiT 模型的图像与视频生成推理
- 多 GPU 环境下对 DiT 推理做并行与量化部署
- 通过 OpenAI 兼容 API 对外提供扩散模型生成服务
- 在 ComfyUI 工作流中启用缓存与量化加速

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L1: ⚡️🎉A PyTorch-native Inference Engine with Cache, Parallelism, Quantization and CPU Offload for DiTs
> L5:  Cache-DiT is fast, easy to use, and flexible for various DiTs. It is a PyTorch-native inference engine with cache, 

## 星数曲线

```mermaid
xychart-beta
    title "vipshop/cache-dit 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1315 --> 1322
    line [1317, 1316, 1317, 1318, 1319, 1320, 1321]
```

2026-12-10 1,317 → 2026-12-22 1,321（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9fd6bc9de76a` · [字段定义](../../DATASET.md)*
