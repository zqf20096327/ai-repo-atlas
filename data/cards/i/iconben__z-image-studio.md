# iconben/z-image-studio

⭐ 131 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/iconben/z-image-studio) · 个人维护

**为本地用户运行 Z-Image-Turbo 文生图/修图的 CLI、WebUI 与 MCP 服务**

围绕 Tongyi-MAI/Z-Image-Turbo 模型（diffusers 加载，含量化变体）提供的工具，包含三种使用形态：终端 CLI（生成/编辑/inpaint）、Web UI（交互生成、历史浏览、LoRA 管理、多语言）、以及 MCP Server（stdio/SSE/Streamable HTTP 供 AI agent 调用）。针对 NVIDIA CUDA、AMD ROCm（仅 Linux）、Intel XPU、Apple Silicon MPS 做了适配，无兼容 GPU 时回退 CPU。提供 uv/pip、Windows 安装包与 Docker 部署方式。Python ≥3.11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、Web UI、MCP Server 三种接口，支持文生图、img2img 与蒙版 inpainting
- 适配 NVIDIA CUDA / AMD ROCm / Intel XPU / Apple Silicon MPS，无 GPU 时回退 CPU
- Web UI 支持最多 4 个 LoRA 及每-LoRA 强度、历史检索、多语言界面
- MCP Server 提供 generate/img2img/inpaint/list_models/list_history 工具

## 适用场景

- 在本地 Mac/Windows/Linux 机器上用 Z-Image-Turbo 生成和编辑图片
- 把图像生成能力通过 MCP 接入 Claude Desktop、cline、Gemini CLI 等 agent
- 通过 Web UI 管理与复用历史生成记录、LoRA 组合

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L17: A CLI, a web UI, and an MCP server for **Z-Image-Turbo** image generation and editing (`Tongyi-MAI/Z-Image-Turbo` a
> L25:  * **CLI**: Generate, edit, and inpaint images from the terminal.
> L50: * **MCP Server (stdio + SSE + Streamable HTTP)**: Expose image generation, img2img, inpainting, model listing, and 

## 星数曲线

```mermaid
xychart-beta
    title "iconben/z-image-studio 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-24"]
    y-axis "stars" 129 --> 132
    line [130, 131, 131]
```

2026-11-25 130 → 2026-12-24 131（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eef67ef67eab` · [字段定义](../../DATASET.md)*
