# srihari2020/Prism

⭐ 3 · Python · 推送 2026-11-19 · [GitHub](https://github.com/srihari2020/Prism) · [官网](https://huggingface.co/Srihari2020/prism-auto-studio) · 个人维护

**本地 AI 图像生成工作室：按提示自动路由写实/动漫双引擎**

基于 Diffusers 与 Streamlit 构建的零配置本地图像生成工作室：自动检测提示词意图，在 RealVisXL V5.0 Lightning（写实，10 步）与 Animagine XL 3.1（动漫，22 步）两个引擎间路由，提供 Danbooru 角色标签映射、最佳长宽比选择与常开的 1.5x Hires 二次 img2img 细节增强。针对 8GB VRAM GPU 做了优化（bfloat16、CPU offload、VAE tiling、CUDA 缓存清理）。通过 git clone 源码安装，pip 装依赖后 streamlit 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写实/动漫双引擎自动路由，按提示词加载匹配模型
- Danbooru 角色标签映射与对话填充词清理
- 常开 1.5x Hires Fix 细节增强（strength=0.28）
- 8GB VRAM 优化：CPU offload、VAE tiling、引擎切换时清理 CUDA 缓存

## 适用场景

- 本地生成写实风格或动漫风格图像
- 在 8GB 显存 GPU 上运行 SDXL 图像生成
- 通过 Danbooru 标签精确生成特定动漫角色形象

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L19: **Prism Auto Studio** is a zero-config, self-contained local image generation studio built with **Diffusers** and *
> L22: - **Automatic Dual-Engine Routing**: Detects whether your prompt calls for photorealism or 2D anime and loads the m

## 星数曲线

```mermaid
xychart-beta
    title "srihari2020/Prism 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a351618fe1fb` · [字段定义](../../DATASET.md)*
