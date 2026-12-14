# Panchovix/stable-diffusion-webui-reForge

⭐ 1,045 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/Panchovix/stable-diffusion-webui-reForge) · 个人维护

**基于 ComfyUI 后端的 Stable Diffusion WebUI 图像/视频/音频生成界面**

在 Stable Diffusion WebUI 基础上构建的 Gradio 平台，后端为内嵌的 ComfyUI 副本，提供 txt2media、Video、Audio、3D、Extras、ControlNet 等标签页。除 SD1/SD2/SDXL 外，原生支持 MOSS-Image、Anima、MiniMax H3、Flux2、Wan 2.2、Hunyuan3D、Stable Audio 等模型家族的采样。资源管理由 ComfyUI 的动态 VRAM 分页接管，无参数时 SDXL 可在 4GB 显存、SD1.5 在 2GB 显存运行。通过 git clone 安装，Windows/Linux 提供启动脚本，支持第三方扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ComfyUI 后端配合 Gradio 6.33.0 前端，多模态标签页覆盖图像、视频、音频、3D
- 支持 20+ 模型家族：MOSS-Image、Anima、Flux2、Wan 2.2、Hunyuan3D 等
- 动态 VRAM 分页加载，无 flag 时 SDXL 4GB / SD1.5 2GB 显存可运行
- 多 GPU 控制：CPU offloading、CFG split、主 GPU 指定

## 适用场景

- 通过网页界面用多种扩散模型生成图像和视频
- 在显存有限的 GPU 上运行 SDXL
- 加载 A1111 兼容的第三方扩展和 LoRA

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Stable Diffusion WebUI Forge/reForge is a platform on top of Stable Diffusion WebUI (based on Gradio) to make develo
> L79: Besides SD1, SD2 and SDXL checkpoints, reForge generates natively with the model families below. They sample with C
> L111: Without any cmd flag, reForge can run SDXL with 4GB vram and SD1.5 with 2GB vram.

## 星数曲线

```mermaid
xychart-beta
    title "Panchovix/stable-diffusion-webui-reForge 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-14"]
    y-axis "stars" 1043 --> 1045
    line [1044, 1044]
```

2026-12-13 1,044 → 2026-12-14 1,044（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `cd0ce0fb6014` · [字段定义](../../DATASET.md)*
