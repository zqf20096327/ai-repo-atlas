# Panchovix/stable-diffusion-webui-reForge

⭐ 1,050 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Panchovix/stable-diffusion-webui-reForge) · 个人维护

**基于 ComfyUI 后端的 Stable Diffusion 多模态生成 WebUI**

在 Stable Diffusion WebUI（Gradio）之上构建的平台，后端采用 ComfyUI（comfy/ 目录逐字同步），通过 modules_forge 做参数翻译与模型加载。支持 SD1/SD2/SDXL 及 MOSS-Image、Anima、MiniMax H3、Wan 2.2、Flux2、ACE-Step 等模型家族，覆盖图像、视频（含音频）、音频/音乐与 3D 生成，另有 Extras/ControlNet 的深度、检测、分割管线。宣称 SDXL 4GB、SD1.5 2GB 显存即可运行。安装需 Python 3.12（3.11–3.14 支持）与 Git，通过 git clone 后运行启动脚本，旧版第三方扩展在 Gradio 6 下可能不兼容。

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

- ComfyUI 后端 + Gradio 6.33.0 前端，支持图像、视频、音频、3D 四类生成
- 原生支持 SD1/SD2/SDXL 之外的约 20 个模型家族（Wan 2.2、Flux2、MiniMax、ACE-Step 等）
- 无参数时 SDXL 需 4GB 显存、SD1.5 需 2GB 显存，支持 MultiGPU/卸载控制
- 通过 git clone 安装，main/dev/main-pre-newbackend 三个分支可选

## 适用场景

- 在浏览器里用 txt2media/img2img 生成图像
- 用 Wan/HuMo/MiniMax H3 做文生视频与图生视频
- 用 Stable Audio/ACE-Step/YuE2 从文本生成音乐
- 用 Hunyuan3D、TRELLIS.2 等 3D 标签页生成交互式 3D 模型

## 场景标签

`图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: Stable Diffusion WebUI Forge/reForge is a platform on top of Stable Diffusion WebUI (based on Gradio) to make develo
> L79: Besides SD1, SD2 and SDXL checkpoints, reForge generates natively with the model families below. They sample with C

## 星数曲线

```mermaid
xychart-beta
    title "Panchovix/stable-diffusion-webui-reForge 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 1043 --> 1051
    line [1044, 1045, 1046, 1045, 1046, 1049, 1050]
```

2026-12-13 1,044 → 2026-12-25 1,050（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `71ebc2c850ac` · [字段定义](../../DATASET.md)*
