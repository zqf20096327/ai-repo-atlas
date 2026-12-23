# wildminder/awesome-ltx2

⭐ 608 · 推送 2026-12-20 · [GitHub](https://github.com/wildminder/awesome-ltx2) · 个人维护

**面向 ComfyUI 用户的 LTX-2 模型、编码器与 LoRA 资源清单**

围绕 LTX-2 视频生成套件维护的策展清单：收录官方与社区模型权重（含 bf16/fp8/int8/nvfp4/GGUF 多种量化格式的下载表）、文本编码器、视频与音频 VAE、多种用途的 LoRA，以及可配合 ComfyUI 使用的工具与节点包（桌面版整合应用、低显存 LoRA 训练节点、WanGP 模型包、不可见水印组件、稀疏编辑方法）。面向在 ComfyUI 中运行或训练 LTX-2 的用户与开发者，供按显存与需求检索资源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 LTX-2/2.3/2.5 版本与精度（bf16/int8/nvfp4/w4a8/GGUF）组织权重下载表
- 收录多个工具：低显存桌面应用、18GB VRAM 多卡 LoRA 训练节点包、约 6GB VRAM 的 WanGP 模型包
- 含 LTX-2 不可见水印权重（PixelSeal/AudioSeal）及启用参数说明
- 罗列 IC-LoRA、ID-LoRA、control 类 LoRA 等多种衍生权重

## 适用场景

- 在 ComfyUI 中为不同显存条件挑选合适的 LTX-2 权重格式
- 查找 LTX-2 官方模型仓库与社区量化版本
- 寻找 LTX-2 的 LoRA 训练工具与视频水印组件

## 场景标签

`视频生成` `精选清单` · 领域:内容生成

## 证据(README 行号)

> L1: # Awesome LTX-2
> L3: A curated list of models, text encoders, and tools for the LTX-2 video generation suite.
> L89: ## ▓ Models

## 星数曲线

```mermaid
xychart-beta
    title "wildminder/awesome-ltx2 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-16", "2026-12-17", "2026-12-23"]
    y-axis "stars" 604 --> 609
    line [605, 606, 605, 607, 606, 608, 608]
```

2026-11-24 605 → 2026-12-23 608（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `97c8ee8c8787` · [字段定义](../../DATASET.md)*
