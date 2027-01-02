# vipshop/cache-dit

⭐ 1,333 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/vipshop/cache-dit) · [官网](https://cache-dit.readthedocs.io) · 组织维护 · 中文 README

**DiT 模型推理引擎：缓存/并行/量化/卸载加速扩散模型**

面向 DiT（Diffusion Transformer）管线的 PyTorch 原生推理引擎，提供缓存运行时（V1/V2，AutoCache 默认 V2）、并行（Ulysses/TP）、训练-free 量化转换（NVFP4、FP8 权重）、CPU offload 与多种注意力后端（FA-2/3、ffpa-attn、Sage-2/3）。覆盖 60+ DiT pipeline 家族（150+ 变体），提供 generate/serve/convert 三个 CLI，serve 暴露 OpenAI 兼容 API。已集成 ComfyUI 等社区项目。支持 NVIDIA GPU、华为昇腾 NPU、AMD GPU 与摩尔线程 MUSA（经 torchada）。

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

- 统一缓存运行时 V1/V2，AutoCache 默认 V2
- train-free 量化转换 CLI（31G→14G 示例）
- OpenAI 兼容 serve API（/v1/videos、/v1/images/generations）
- ComfyUI 集成，缓存/量化/并行在 Ray worker 内执行

## 适用场景

- 加速 FLUX、Qwen-Image、MiniMax-H3 等 DiT 模型的图像/视频生成推理
- 多 GPU 环境下并行部署扩散模型服务
- 将全精度 checkpoint 一次性转换为量化版本以减小体积
- 在 ComfyUI 工作流中启用缓存与量化加速

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L1: ⚡️🎉A PyTorch-native Inference Engine with Cache, Parallelism, Quantization and CPU Offload for DiTs
> L5:  Cache-DiT is fast, easy to use, and flexible for various DiTs. It is a PyTorch-native inference engine with cache, 

## 星数曲线

```mermaid
xychart-beta
    title "vipshop/cache-dit 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1315 --> 1334
    line [1317, 1316, 1317, 1318, 1319, 1320, 1321, 1323, 1325, 1326, 1332, 1333, 1333]
```

2026-12-10 1,317 → 2027-01-02 1,333（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `885574db0dba` · [字段定义](../../DATASET.md)*
