# vipshop/cache-dit

⭐ 1,321 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/vipshop/cache-dit) · [官网](https://cache-dit.readthedocs.io) · 组织维护 · 中文 README

**为 DiT 扩散模型提供缓存/量化/并行的推理引擎**

Cache-DiT 是一个 PyTorch 原生的 DiT 推理引擎，提供缓存加速、量化、并行、CPU offload 与注意力后端（FA-2/3、Sage-2/3 等），覆盖 60+ DiT 管线家族，原生运行于 NVIDIA GPU、华为昇腾 NPU 与 AMD GPU。提供 generate 与 serve CLI，serve 可暴露 OpenAI 兼容 API（含 /v1/videos 与图像生成端点），并提供无训练量化转换工作流；已集成 ComfyUI 等社区项目。安装方式为 pip，另提供 CUDA 13 wheel。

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

- 缓存、量化、并行、CPU offload 一体的 DiT 推理引擎
- OpenAI 兼容 serve API 与 generate CLI
- 无训练量化路径（如 NVFP4/FP8 转换，31G→14G）
- 原生支持 NVIDIA GPU、华为昇腾 NPU 与 AMD GPU

## 适用场景

- 加速 FLUX 等 DiT 模型的图像/视频生成推理
- 通过 OpenAI 兼容 API 部署 DiT 生成模型
- 对全精度检查点做量化转换后部署
- 在 ComfyUI 工作流中使用缓存与量化加速

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L1: ⚡️🎉A PyTorch-native Inference Engine with Cache, Parallelism, Quantization and CPU Offload for DiTs
> L5:  Cache-DiT is fast, easy to use, and flexible for various DiTs. It is a PyTorch-native inference engine with cache, 
> L24:  Serve CLI : To serve a model through the OpenAI-compatible API, use cache_dit.serve . The MiniMax-H3 command below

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `724da13256fd` · [字段定义](../../DATASET.md)*
