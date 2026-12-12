# potnuruharshavardhan77319-bit/forge-webui-local-ai

⭐ 80 · HTML · 推送 2026-12-10 · [GitHub](https://github.com/potnuruharshavardhan77319-bit/forge-webui-local-ai) · 个人维护

**在浏览器中通过本地 Stable Diffusion 模型生成图像的 Web 界面**

面向 Windows 用户的本地 AI 图像生成 Web 应用：浏览器界面内以 prompt 调用本地 Stable Diffusion checkpoint 与 LoRA 出图，支持切换采样器、步数与分辨率并渲染变体，提供 img2img 与局部重绘（inpainting）视图。模型以 portable 文件夹形式集中存放便于切换；内置 OpenAI 兼容的本地 API server，可将同一工作流暴露给其他工具。要求 Windows 10/11 x64 与联网获取应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- prompt-to-image 生成，可选 checkpoint 与 LoRA
- img2img 与 inpainting 局部重绘
- 本地 API server 提供 OpenAI 兼容端点
- FP8/GGUF 模型低显存推理（支持内存卸载）

## 适用场景

- 在本地浏览器界面里用 Stable Diffusion 出图
- 对已有图片做整图或选区重绘
- 通过本地 API 把生图流程接入其他工具

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L15: Inside the Forge WebUI studio, a prompt becomes an image through local Stable Diffusion checkpoints and LoRAs. The 
> L24: |Low-VRAM inference|Runs FP8 and GGUF models with memory offloading on supported NVIDIA GPUs.|

## 星数曲线

```mermaid
xychart-beta
    title "potnuruharshavardhan77319-bit/forge-webui-local-ai 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 79 --> 81
    line [80, 80]
```

2026-12-10 80 → 2026-12-12 80（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `ce710b56cbba` · [字段定义](../../DATASET.md)*
