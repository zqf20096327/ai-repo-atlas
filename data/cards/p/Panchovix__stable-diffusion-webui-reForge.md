# Panchovix/stable-diffusion-webui-reForge

⭐ 1,051 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Panchovix/stable-diffusion-webui-reForge) · 个人维护

**基于 ComfyUI 后端的扩散模型 WebUI：生成图像、视频、音频与 3D 资产**

reForge 是构建在 AUTOMATIC1111 Stable Diffusion WebUI / Forge 之上的分支，后端切换为 ComfyUI，界面基于 Gradio 6。提供 txt2media、img2img、Video、Audio、3D、Extras 与 ControlNet 等标签页，支持 SD 1.x/2.x/SDXL 经典 checkpoint 以及扩散模型、文本编码器、VAE 分离加载的新模型。通过 /sdapi/v1/txt2img 等 API 暴露功能，附带移植与内置的十余个扩展（ADetailer、Regional Prompter、LoRA block weight 等）。安装需 Git 与 Python 3.12，Windows/Linux 分别提供启动脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ComfyUI 后端 + Gradio 6 界面，覆盖图像、视频、音频、3D 四类生成
- 支持扩散模型、文本编码器与 VAE 文件分离加载
- txt2media/img2img/Video/Audio/3D 多标签页与 API（/sdapi/v1/txt2img）
- 提供大量针对 Gradio 6 更新的扩展移植与内置功能

## 适用场景

- 在同一 WebUI 中使用 SD1.5/SDXL 与新一代 DiT 等模型生成图像
- 从文本生成带音频的视频或音乐
- 通过 ControlNet、ADetailer 等扩展做图像编辑与后处理

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L1: # Stable Diffusion WebUI reForge
> L3: reForge is a Forge fork built on AUTOMATIC1111's Stable Diffusion WebUI. Generate images, video, audio and 3D assets
> L57: Use **txt2media** for images (`/sdapi/v1/txt2img` in the API), **img2img** for edits, and the **Video**, **Audio** 

## 星数曲线

```mermaid
xychart-beta
    title "Panchovix/stable-diffusion-webui-reForge 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2027-01-01"]
    y-axis "stars" 1043 --> 1052
    line [1044, 1045, 1046, 1045, 1046, 1049, 1050, 1051, 1051]
```

2026-12-13 1,044 → 2027-01-01 1,051（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `2986ed81f5f0` · [字段定义](../../DATASET.md)*
