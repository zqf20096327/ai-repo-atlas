# Panchovix/stable-diffusion-webui-reForge

⭐ 1,051 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Panchovix/stable-diffusion-webui-reForge) · 个人维护

**基于 ComfyUI 后端与 Gradio 的扩散模型多模态生成 WebUI**

在 Stable Diffusion WebUI（Gradio）之上的平台，为开发与推理提速、优化资源管理；后端采用 ComfyUI（comfy/ 目录按 upstream 提交同步并以补丁序列跟踪本地修改）。除 SD1/SD2/SDXL 外原生支持多组模型家族，UI 提供 txt2media、Video、Audio、3D、Extras/ControlNet 等标签页。无命令行参数时可运行 SDXL（4GB 显存）与 SD1.5（2GB 显存）；安装需 Python 3.12（支持 3.11–3.15）与 Git，通过脚本启动，可选 uv 加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 ComfyUI 后端，comfy/ 目录按 upstream 提交同步并用可复现补丁序列跟踪修改
- 原生支持 SD1/SD2/SDXL 之外的多个模型家族，含文生视频、文生音频、文生 3D 标签页
- 无 cmd 参数可运行 SDXL 4GB 显存、SD1.5 2GB 显存
- 多 GPU/卸载控制（CPU offloading、2+ GPU 的 CFG split）

## 适用场景

- 在浏览器界面中用 SDXL/Flux2 等模型生成与编辑图像
- 通过 Video/Audio 标签页用 Wan、MiniMax 等家族做文生视频、文生音乐
- 以 Hunyuan3D/TRELLIS.2 生成 3D 模型并交互预览
- 在低显存设备上运行扩散模型推理

## 场景标签

`图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: Stable Diffusion WebUI Forge/reForge is a platform on top of Stable Diffusion WebUI (based on Gradio) to make develo
> L73: reForge runs on the ComfyUI backend. `comfy/` and `node_helpers.py` are synced from ComfyUI at the commit named in 
> L83: Besides SD1, SD2 and SDXL checkpoints, reForge generates natively with the model families below. They sample with C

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `3bed05bfd64c` · [字段定义](../../DATASET.md)*
