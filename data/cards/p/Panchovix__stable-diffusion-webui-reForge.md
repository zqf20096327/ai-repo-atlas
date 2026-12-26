# Panchovix/stable-diffusion-webui-reForge

⭐ 1,050 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Panchovix/stable-diffusion-webui-reForge) · 个人维护

**基于 ComfyUI 后端的 Stable Diffusion 多模态生成 WebUI**

在 Stable Diffusion WebUI 基础上构建的平台，后端为 ComfyUI 代码副本，前端用 Gradio，从图像生成扩展到视频、音频、3D 模型等多个生成标签页。原生支持 SD1/SD2/SDXL 之外的十余个模型家族（MOSS-Image、Anima、MiniMax H3、Wan 2.2、Flux2、ACE-Step 等），采样走 ComfyUI 的 sampler/scheduler，部分场景输出与 ComfyUI 逐位一致。资源管理重写后无参数即可用 4GB 显存跑 SDXL、2GB 跑 SD1.5。通过 git clone 后运行启动脚本使用，需 Python 3.11–3.14 与 Git。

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

- ComfyUI 后端 + Gradio 6 前端，覆盖图像、视频、音频、3D 四类生成
- 原生支持十余个模型家族，含文生视频、文生音乐、Hunyuan3D/TRELLIS.2 3D 生成
- 重写资源管理：无 cmd flag 时 SDXL 4GB 显存、SD1.5 2GB 显存可运行
- 多 GPU 控制、CPU offload 与动态 VRAM 分页等显存管理选项

## 适用场景

- 在一个 WebUI 里用不同模型家族生成图像、视频、音乐和 3D 模型
- 低显存显卡上运行 SDXL/SD1.5 生成
- 使用兼容 A1111 hook 的第三方扩展并迁移到 Gradio 6 环境

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Stable Diffusion WebUI Forge/reForge is a platform on top of Stable Diffusion WebUI (based on Gradio) to make develo
> L69: reForge runs on the ComfyUI backend. `comfy/` and `node_helpers.py` are a verbatim copy of ComfyUI at the commit na
> L79: Besides SD1, SD2 and SDXL checkpoints, reForge generates natively with the model families below. They sample with C

## 星数曲线

```mermaid
xychart-beta
    title "Panchovix/stable-diffusion-webui-reForge 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1043 --> 1051
    line [1044, 1045, 1046, 1045, 1046, 1049, 1050, 1050]
```

2026-12-13 1,044 → 2026-12-26 1,050（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6f7b544fffb2` · [字段定义](../../DATASET.md)*
