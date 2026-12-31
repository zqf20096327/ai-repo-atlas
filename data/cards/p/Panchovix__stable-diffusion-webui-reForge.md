# Panchovix/stable-diffusion-webui-reForge

⭐ 1,051 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Panchovix/stable-diffusion-webui-reForge) · 个人维护

**基于 ComfyUI 后端与 Gradio 的图像/视频/音频/3D 生成 WebUI**

在 Stable Diffusion WebUI 基础上构建的平台，后端为 ComfyUI（comfy/ 目录按上游 commit 同步并施加补丁），前端基于 Gradio 6.33.0，提供 txt2media、img2img、Video、Audio、3D（Hunyuan3D/TRELLIS.2 等）与 Extras/ControlNet 标签页。内置 MultiGPU 支持：跨 2 块以上 GPU 聚合 VRAM 加载大模型，提供溢出分片、流水线并行、张量并行三种模式，并支持 LLM 文本编码器（Qwen3 等）分片。支持 SD1/SD2/SDXL 及多个模型家族，采样与 ComfyUI 在指定位上逐位一致。安装需 Python 3.12（3.11–3.15 支持）与 Git，通过 git clone 后运行启动脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MultiGPU：跨 GPU 聚合 VRAM，支持溢出分片/流水线并行/张量并行
- ComfyUI 后端以补丁形式同步上游，带逐位一致性验证工具
- 支持图像、视频、音频、3D 多模态生成标签页与 LoRA、ControlNet
- 支持 sdnq 运行时权重量化与 Triton 量化 FlashAttention

## 适用场景

- 在一个 WebUI 里用不同家族的扩散模型生成图像、视频、音频与 3D 内容
- 用多块 GPU 加载超过单卡 VRAM 的扩散模型与大文本编码器
- 配合已移植的第三方扩展进行 A1111 风格的生成工作流

## 场景标签

`图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: Stable Diffusion WebUI Forge/reForge is a platform on top of Stable Diffusion WebUI (based on Gradio) to make develo
> L68: reForge includes built-in, in-process MultiGPU support to **aggregate VRAM across 2 or more GPUs** (identical or mi
> L105: Besides SD1, SD2 and SDXL checkpoints, reForge generates natively with the model families below. They sample with 

## 星数曲线

```mermaid
xychart-beta
    title "Panchovix/stable-diffusion-webui-reForge 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 1043 --> 1052
    line [1044, 1045, 1046, 1045, 1046, 1049, 1050, 1051, 1051]
```

2026-12-13 1,044 → 2026-12-31 1,051（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `1b41b6f703c0` · [字段定义](../../DATASET.md)*
