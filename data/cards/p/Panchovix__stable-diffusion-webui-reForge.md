# Panchovix/stable-diffusion-webui-reForge

⭐ 1,044 · Python · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/Panchovix/stable-diffusion-webui-reForge) · 个人维护

**基于 ComfyUI 后端的 Stable Diffusion WebUI 平台，支持图像/视频/音频/3D 生成**

在 Stable Diffusion WebUI 基础上构建的 Gradio 平台，以 ComfyUI 作为推理后端（comfy/ 目录为逐字复制并周期同步）。除 SD1/SD2/SDXL 外原生支持 MOSS-Image、Anima、MiniMax H3、LTX 2.5、Flux2、Wan 2.2、Hunyuan3D 等多个模型家族，UI 提供 txt2media、Video、Audio、3D 等标签页。重写了资源管理：动态 VRAM 分页默认开启，无参数时 SDXL 可在 4GB 显存、SD1.5 在 2GB 显存下运行；支持 MultiGPU/CPU offload 控制与多种 attention 后端。需 Python 3.11-3.14 与 Git，通过 git clone 后运行启动脚本。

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

- ComfyUI 后端逐字同步，部分模型输出与 ComfyUI 逐位一致
- 无参数运行 SDXL 需 4GB 显存、SD1.5 需 2GB 显存（L102）
- txt2media/Video/Audio/3D 多模态生成标签页与互动 3D 预览
- 动态 VRAM、pinned memory、异步 offload 等显存管理开关

## 适用场景

- 在一个 WebUI 里生成图像、视频、音频与 3D 模型
- 低显存 GPU 上运行 SDXL/SD1.5 生成
- 使用 Wan、MiniMax、ACE-Step 等新模型家族做生成
- 通过 ControlNet/Extras 使用深度、检测、分割与超分辨率管线

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Stable Diffusion WebUI Forge/reForge is a platform on top of Stable Diffusion WebUI (based on Gradio) to make develo
> L70: Besides SD1, SD2 and SDXL checkpoints, reForge generates natively with the model families below. They sample with C


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `142dbfe6fac2` · [字段定义](../../DATASET.md)*
