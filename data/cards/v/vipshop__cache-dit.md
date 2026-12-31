# vipshop/cache-dit

⭐ 1,332 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/vipshop/cache-dit) · [官网](https://cache-dit.readthedocs.io) · 组织维护 · 中文 README

**面向 DiT 模型的 PyTorch 原生推理引擎：缓存/量化/并行/卸载**

Cache-DiT 是一个 PyTorch 原生的 DiT（扩散 Transformer）推理引擎，提供缓存运行时（AutoCache V1/V2）、量化工作流（train-free 权重转换）、并行、CPU offload 与注意力后端（FA-2/3、ffpa-attn、Sage-2/3）。支持 NVIDIA GPU、华为昇腾 NPU、AMD GPU 与摩尔线程 MUSA GPU，覆盖 60+ DiT pipeline 家族。通过 generate/serve/convert 等 CLI 使用，serve 提供 OpenAI 兼容 API，并已与 ComfyUI 集成。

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

- 统一缓存运行时，AutoCache 默认 V2 派发路径
- 提供 generate/serve/convert CLI，serve 暴露 OpenAI 兼容 API
- 跨硬件运行：NVIDIA GPU、昇腾 NPU、AMD GPU、摩尔线程 MUSA（经 torchada）
- 覆盖 60+ DiT pipeline 家族（150+ 变体），并与 ComfyUI 集成

## 适用场景

- 为 FLUX、MiniMax-H3、Qwen-Image 等视频/图像生成模型加速推理
- 将全精度权重转换为量化模型后以 OpenAI 兼容 API 提供服务
- 在 ComfyUI 工作流中启用缓存、量化与并行加速
- 在昇腾/MUSA 等国产或非 NVIDIA 硬件上运行 DiT 推理

## 场景标签

`推理引擎` `模型量化` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: ⚡️🎉A PyTorch-native Inference Engine with Cache, Parallelism, Quantization and CPU Offload for DiTs
> L5:  Cache-DiT is fast, easy to use, and flexible for various DiTs. It is a PyTorch-native inference engine with cache, 
> L28:  Serve CLI : To serve a model through the OpenAI-compatible API, use cache_dit.serve . The MiniMax-H3 command below

## 星数曲线

```mermaid
xychart-beta
    title "vipshop/cache-dit 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 1315 --> 1333
    line [1317, 1316, 1317, 1318, 1319, 1320, 1321, 1323, 1325, 1326, 1332]
```

2026-12-10 1,317 → 2026-12-31 1,332（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9885a946a279` · [字段定义](../../DATASET.md)*
