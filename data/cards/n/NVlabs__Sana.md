# NVlabs/Sana

⭐ 10,038 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/NVlabs/Sana) · [官网](https://nvlabs.github.io/Sana/docs/) · 组织维护

**面向开发者的高效图像/视频生成模型训练与推理代码库**

NVIDIA Labs 维护的生成模型代码库，包含 SANA 系列图像与视频生成模型的完整训练和推理流水线，覆盖 SANA、SANA-1.5、SANA-Sprint、SANA-Video 多个版本，以及世界模型（SANA-WM）、流式编辑（SANA-Streaming）、机器人（SANA-Robot）分支和 Sol 推理引擎、Sol-RL 后训练配方。提供多尺度训练代码（DDP/FSDP、WebDataset）、模型权重发布、量化推理路径，并被 diffusers、ComfyUI、SGLang 生态接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 SANA 系列图像与视频模型的训练与推理完整代码
- 发布从 600M 到 5B 的多档模型权重与 2K/4K 分辨率模型
- 支持 8bit/4bit 量化推理路径（如 8GB VRAM 运行 Sana）
- Sol Engine 推理加速与 Sol-RL NVFP4 后训练配方

## 适用场景

- 训练或微调自己的文生图/文生视频模型
- 在消费级 GPU 上运行量化版 Sana 生成图像
- 基于 SANA-WM 做世界模型与具身智能研究
- 通过 SGLang 部署 OpenAI 兼容 API 服务

## 场景标签

`图像生成` `视频生成` `模型训练` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L30: **SANA** is an efficiency-oriented codebase for high-resolution image and video generation, providing complete trai
> L53: - 🔥 [2026/02] 🚀 **SANA is now supported in SGLang!** High-performance serving with OpenAI-compatible API. [[Guidanc
> L61: - ✅ [2025/11/6] 📺**SANA-Video** is merged into diffusers. How to use.

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/Sana 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 9827 --> 10057
    line [9846, 9856, 9860, 9862, 9863, 9866, 9872, 9897, 9908, 9915, 9916, 9919, 9936, 9949, 9958, 9957, 9969, 9986, 10013, 10021, 10024, 10027, 10033, 10037, 10038]
```

2026-11-18 9,846 → 2026-12-17 10,038（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `480a3289ebf5` · [字段定义](../../DATASET.md)*
