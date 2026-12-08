# NVlabs/Sana

⭐ 9,986 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/NVlabs/Sana) · [官网](https://nvlabs.github.io/Sana/docs/) · 组织维护

**NVIDIA 的高效图像/视频生成模型库与训练推理管线**

SANA 是面向高分辨率图像与视频生成的效率导向代码库，提供完整训练与推理管线，覆盖 SANA、SANA-1.5、SANA-Sprint（一步/少步生成）、SANA-Video 系列、世界模型 SANA-WM、流式编辑 SANA-Streaming、SANA-Robot 及 Sol-RL 后训练配方等子项目。README 列出各版本模型权重、HuggingFace Demo、ComfyUI 节点、SGLang 服务支持、diffusers 集成，代码库采用 Apache 2.0 许可。面向生成模型研究者与开发者。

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

- 提供图像与视频生成的完整训练与推理管线
- 包含一步/少步生成（SANA-Sprint）与 4K 分辨率推理支持
- 8bit/4bit 量化推理可在 8GB GPU 显存内运行
- 模型已集成到 diffusers、ComfyUI 与 SGLang

## 适用场景

- 文本生成高分辨率图像与视频
- 在消费级 GPU 上运行量化后的生成模型
- 对生成模型进行 LoRA 微调或 RL 后训练
- 通过 ComfyUI 工作流或 SGLang API 部署生成服务

## 场景标签

`图像生成` `视频生成` `微调` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L29: **SANA** is an efficiency-oriented codebase for high-resolution image and video generation, providing complete trai
> L3:  📚 Docs | SANA | SANA-1.5 | SANA-Sprint | SANA-Video | SANA-Video 2.0 | SANA-Video 2.5 | SANA-WM | SANA-Streaming | 

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/Sana 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 9775 --> 9986
    line [9792, 9805, 9814, 9826, 9827, 9826, 9839, 9842, 9846, 9856, 9860, 9862, 9863, 9866, 9872, 9897, 9908, 9915, 9916, 9919, 9936, 9949, 9958, 9957, 9969, 9969]
```

2026-11-08 9,792 → 2026-12-08 9,969（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a821e205a4b0` · [字段定义](../../DATASET.md)*
