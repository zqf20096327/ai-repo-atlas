# Panchovix/stable-diffusion-webui-reForge

⭐ 1,049 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Panchovix/stable-diffusion-webui-reForge) · 个人维护

**基于 ComfyUI 后端的 Stable Diffusion 多模态生成 WebUI**

在 Stable Diffusion WebUI 基础上重构的 Gradio 界面平台，后端直接内置 ComfyUI 代码副本（GPL-3.0），通过 modules_forge 将启动参数转换为 ComfyUI flags。除 SD1/SD2/SDXL 外原生支持 20 余个模型家族，覆盖文本生成图像、视频、音频/音乐与 3D 模型（Hunyuan3D、TRELLIS.2 等），提供 txt2media、Video、Audio、3D、Extras、ControlNet 等标签页。资源管理方面默认启用动态 VRAM 分页，官方声明无参数下 SDXL 需 4GB 显存、SD1.5 需 2GB。安装需 Python 3.11–3.14 与 Git，通过脚本启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ComfyUI 后端同步机制（comfy_upstream.txt 锁定提交，部分场景输出逐位一致）
- 原生支持 20+ 模型家族，覆盖图像/视频/音频/3D 生成
- 动态 VRAM 分页：声明无 flag 下 SDXL 4GB 显存、SD1.5 2GB 显存可运行
- Gradio 6.33.0 界面，多 GPU/卸载控制面板

## 适用场景

- 在一个界面里用 SDXL、Wan、Flux2 等多家族模型生成图像和视频
- 低显存显卡上运行 SDXL / SD1.5 生成
- 通过 ControlNet 与 Extras 标签页运行深度、检测、分割与超分辨率管线
- 为第三方扩展开发 A1111 兼容钩子（extensions_contract 文档）

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: Stable Diffusion WebUI Forge/reForge is a platform on top of Stable Diffusion WebUI (based on Gradio) to make develo
> L69: reForge runs on the ComfyUI backend. `comfy/` and `node_helpers.py` are a verbatim copy of ComfyUI at the commit na
> L79: Besides SD1, SD2 and SDXL checkpoints, reForge generates natively with the model families below. They sample with C

## 星数曲线

```mermaid
xychart-beta
    title "Panchovix/stable-diffusion-webui-reForge 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1043 --> 1050
    line [1044, 1045, 1046, 1045, 1046, 1049, 1049]
```

2026-12-13 1,044 → 2026-12-24 1,049（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `63fce59aa221` · [字段定义](../../DATASET.md)*
