# Acly/krita-ai-diffusion

⭐ 11,160 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Acly/krita-ai-diffusion) · [官网](https://www.interstice.cloud) · 个人维护

**Krita 插件：在绘画流程中生成/修补 AI 图像**

Krita 内的生成式 AI 图像插件，面向绘画与修图工作流。提供选区驱动的 inpainting/outpainting、实时绘画、4k/8k 放大、ControlNet 控制层、IP-Adapter 参考图、按图层划分的区域描述、任务队列与历史记录、自定义预设（checkpoint/LoRA/采样器）。后端使用 ComfyUI，可本地运行（自带安装流程）或连接已有/远程服务器，也可使用云生成。需 Krita 6.0.1 以上，本地运行建议 NVIDIA 6GB VRAM 以上显卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选区 inpainting/outpainting 与区域级文字描述
- ControlNet、IP-Adapter、实时绘画等控制生成方式
- 支持自定义 preset、checkpoint、LoRA、采样器
- 以 ComfyUI 为后端，支持本地/远程/云生成

## 适用场景

- 在 Krita 中对画作做生成式填充、扩图或增删对象
- 用草图/线稿/深度图控制生成结果
- 实时查看画布的 AI 演绎以迭代创作
- 本地运行自有模型进行图像放大到 4k/8k

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: This is a plugin to use generative AI in image painting and editing workflows
> L26: * **Inpainting**: Use selections for generative fill, expand, to add or remove objects
> L80: The plugin uses ComfyUI as backend.

## 星数曲线

```mermaid
xychart-beta
    title "Acly/krita-ai-diffusion 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10955 --> 11178
    line [10973, 10983, 10987, 10990, 10994, 10993, 11001, 11009, 11014, 11024, 11027, 11035, 11039, 11052, 11055, 11062, 11071, 11082, 11086, 11097, 11101, 11105, 11110, 11125, 11152, 11160]
```

2026-12-02 10,973 → 2027-01-01 11,160（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b8aa4e10d504` · [字段定义](../../DATASET.md)*
