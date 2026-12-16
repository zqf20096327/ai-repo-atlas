# Panchovix/stable-diffusion-webui-reForge

⭐ 1,045 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/Panchovix/stable-diffusion-webui-reForge) · 个人维护

**基于 ComfyUI 后端的 Stable Diffusion WebUI 图像/视频/音频/3D 生成平台**

在 Stable Diffusion WebUI 基础上构建的 Gradio 平台，后端采用 ComfyUI（comfy/ 目录为逐字拷贝并定期同步）。支持 txt2media、Video、Audio、3D、Extras、ControlNet 等标签页，原生覆盖 SD1/SD2/SDXL 及 MOSS-Image、Anima、Wan 2.2、Flux2、ACE-Step 等模型家族。重做的资源管理支持无命令行参数下 SDXL 用 4GB 显存、SD1.5 用 2GB 显存运行；提供动态 VRAM 分页、CPU offload、cudaMallocAsync 等开关。旧 A1111 显存/精度命令行参数已移除并保留为迁移提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- ComfyUI 后端 + Gradio 6.33.0 界面，含图像、视频、音频、3D 生成标签页
- 原生支持 20+ 模型家族（MOSS-Image、Anima、Wan 2.2、Flux2、Hunyuan3D 等）
- 默认动态 VRAM 分页，无参数下 SDXL 4GB / SD1.5 2GB 显存可运行
- 第三方扩展兼容性对照表与 Gradio 6 迁移说明

## 适用场景

- 在统一 WebUI 中生成图像、视频、音频和 3D 模型
- 在低显存 GPU 上运行 SDXL / SD1.5 推理
- 管理多种扩散模型家族的采样与 LoRA
- 在 A1111 风格界面下使用 ComfyUI 采样器与调度器

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Stable Diffusion WebUI Forge/reForge is a platform on top of Stable Diffusion WebUI (based on Gradio) to make develo
> L79: Besides SD1, SD2 and SDXL checkpoints, reForge generates natively with the model families below. They sample with C
> L111: Without any cmd flag, reForge can run SDXL with 4GB vram and SD1.5 with 2GB vram.

## 星数曲线

```mermaid
xychart-beta
    title "Panchovix/stable-diffusion-webui-reForge 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1043 --> 1046
    line [1044, 1045, 1045]
```

2026-12-13 1,044 → 2026-12-16 1,045（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `01ef2926d631` · [字段定义](../../DATASET.md)*
