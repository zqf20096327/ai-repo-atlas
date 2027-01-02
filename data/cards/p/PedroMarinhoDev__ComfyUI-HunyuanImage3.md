# PedroMarinhoDev/ComfyUI-HunyuanImage3

⭐ 45 · Python · GPL-3.0 · 推送 2026-10-25 · [GitHub](https://github.com/PedroMarinhoDev/ComfyUI-HunyuanImage3) · 个人维护

**在 ComfyUI 中原生运行腾讯 HunyuanImage-3.0 80B 图像模型**

为 ComfyUI 提供腾讯 HunyuanImage-3.0（80B MoE，每步 13B）的原生节点实现，覆盖 Base、Instruct、Instruct-Distil 三个模型，支持文生图、图像编辑（1-3 张输入图）、多图融合与提示词改写；提供 W4A8/int8/bf16 三种量化权重与可选的 Spectrum 加速（50 步模型约 3.4 倍提速）。使用标准 KSampler 与 ComfyUI 自身的显存管理，权重从系统内存按步流式读取，24 GB 显存即可运行，但需约 50 GB 系统内存与 45 GB SSD 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个模型（Instruct-Distil/Instruct/Base）全部支持，标准 KSampler 工作流
- W4A8/int8/bf16 三种量化权重及量化误差、SSIM 对比数据
- 可选 Spectrum 加速使 50 步模型约 3.4 倍提速
- 支持 12-24 GB 显存显卡，权重从系统 RAM 流式读取

## 适用场景

- 在 24 GB 消费级显卡上本地生成 1 百万像素图像
- 对照片做指令式编辑或最多三图融合
- 用提示词改写节点把简短 prompt 扩展成详细描述

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3: Run Tencent's **HunyuanImage-3.0**, an 80-billion-parameter
> L40: Search for **HunyuanImage 3.0 (native)** in ComfyUI-Manager, or install it from the Comfy Registry with `comfy node

## 星数曲线

```mermaid
xychart-beta
    title "PedroMarinhoDev/ComfyUI-HunyuanImage3 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 43 --> 46
    line [45, 44, 45, 45]
```

2026-12-03 45 → 2027-01-02 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `f5cc8817d941` · [字段定义](../../DATASET.md)*
