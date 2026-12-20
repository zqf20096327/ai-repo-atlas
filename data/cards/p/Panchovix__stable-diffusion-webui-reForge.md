# Panchovix/stable-diffusion-webui-reForge

⭐ 1,045 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Panchovix/stable-diffusion-webui-reForge) · 个人维护

**基于 ComfyUI 后端的 Stable Diffusion WebUI 平台，生成图像/视频/音频/3D**

在 Stable Diffusion WebUI（Gradio 界面）之上的平台，后端为 ComfyUI 的逐字副本，支持图像、视频、音频与 3D 模型生成。界面含 txt2media、Video、Audio、3D、Extras/ControlNet 等标签页，原生支持 SD1/SD2/SDXL 及 MOSS-Image、Anima、Wan 2.2、Flux2、ACE-Step 等多模型家族，使用 ComfyUI 的采样器与调度器。资源管理经过重写，无参数时 SDXL 需 4GB 显存、SD1.5 需 2GB；A1111 部分旧命令行标志已移除并保留迁移提示。安装需 Python 3.12（3.11–3.14 受支持）与 Git，通过 git clone 获取后运行启动脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ComfyUI 后端 + Gradio 6.33.0 界面，覆盖图像/视频/音频/3D 生成标签页
- 原生支持 SD1/SD2/SDXL 之外约 20 个模型家族（MOSS-Image、Wan 2.2、Flux2、ACE-Step 等）
- 动态 VRAM 默认开启，模型权重按需分页加载；SDXL 4GB / SD1.5 2GB 显存可运行
- 多 GPU/卸载控制界面，CPU offloading 与 2+ GPU 拆分配置

## 适用场景

- 在 Gradio 网页界面中用文本生成图像、视频、音乐与 3D 模型
- 使用大量扩散模型家族进行图生图、修补、LoRA 与高清修复
- 在低显存显卡上运行 SDXL/SD1.5 推理
- 通过 ControlNet、深度/分割等管线处理图像

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: Stable Diffusion WebUI Forge/reForge is a platform on top of Stable Diffusion WebUI (based on Gradio) to make develo
> L79: Besides SD1, SD2 and SDXL checkpoints, reForge generates natively with the model families below. They sample with C
> L111: Without any cmd flag, reForge can run SDXL with 4GB vram and SD1.5 with 2GB vram.

## 星数曲线

```mermaid
xychart-beta
    title "Panchovix/stable-diffusion-webui-reForge 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1043 --> 1047
    line [1044, 1045, 1046, 1045, 1045]
```

2026-12-13 1,044 → 2026-12-20 1,045（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3e053750d75e` · [字段定义](../../DATASET.md)*
