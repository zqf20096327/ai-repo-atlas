# NVlabs/Sana

⭐ 10,091 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/NVlabs/Sana) · [官网](https://nvlabs.github.io/Sana/docs/) · 组织维护

**面向研究者的高效图像/视频生成模型与训练推理代码库**

NVIDIA Labs 维护的生成模型代码库，包含 SANA 系列（图像生成、1.5 推理时扩展、Sprint 少步生成）与 SANA-Video 系列文本到视频模型，以及世界模型 SANA-WM、流式编辑 SANA-Streaming、机器人世界动作模型 SANA-Robot 和 Sol-RL 强化学习后训练方案，提供完整训练与推理管线、权重发布与文档。附带 Sol-Engine 推理加速分支，并支持通过 diffusers、ComfyUI、SGLang 等方式接入。适合生成模型研究与工程部署场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 SANA 图像与 SANA-Video 视频系列的训练与推理完整管线及权重
- Sol-Engine 分支提供推理加速实现（如单 RTX 5090 运行 MiniMax-H3）
- SANA-Video 已合并入 diffusers，支持 SanaPipeline 等管线
- 提供 Sol-RL 的 NVFP4 rollout / BF16 训练强化学习配方

## 适用场景

- 研究与复现高效文本到图像/视频生成模型
- 在自己的数据上对 SANA 进行后训练（SFT/RL）
- 通过 ComfyUI 或 SGLang 部署 SANA 模型
- 训练与部署世界模型及机器人动作模型

## 场景标签

`图像生成` `视频生成` `强化学习` · 领域:内容生成

## 证据(README 行号)

> L30: **SANA** is an efficiency-oriented codebase for high-resolution image and video generation, providing complete trai
> L51: - 🔥 [2026/04] ⚡ **Sol-RL: NVFP4 Rollout, BF16 Training RL** is available! All training recipes for **SANA**, **FLUX
> L91: - ✅ [2024/12] `diffusers` has Sana! All Sana models in diffusers safetensors are released and diffusers pipeline `S

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/Sana 星数(近 26 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9899 --> 10108
    line [9916, 9919, 9936, 9949, 9958, 9957, 9969, 9986, 10013, 10021, 10024, 10027, 10033, 10037, 10038, 10043, 10045, 10048, 10050, 10054, 10059, 10060, 10071, 10089, 10091, 10091]
```

2026-11-29 9,916 → 2026-12-28 10,091（+175）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e210808b1c1a` · [字段定义](../../DATASET.md)*
