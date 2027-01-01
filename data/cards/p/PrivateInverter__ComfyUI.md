# PrivateInverter/ComfyUI

⭐ 40 · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/PrivateInverter/ComfyUI) · 组织维护

**本地运行的节点式扩散模型生成图形界面与后端**

ComfyUI 提供一个图编辑器：加载 checkpoint、编码提示词、采样、解码、保存，每个步骤都是可替换、串联和复用的节点，工作流以带种子和参数的 JSON 保存以便分享和自动化。支持图像、视频和音频扩散模型，内置 200+ 节点，通过 ComfyUI-Manager 提供 1000+ 社区节点包，并暴露 REST/WebSocket API 供自动化调用。完全本地运行，支持 CUDA、ROCm、DirectML 及 CPU 回退；Windows 提供安装器与便携版两种发行格式，便携版无需 Python 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点图编排 200+ 内置节点，工作流导出为可移植 JSON
- 支持 SD 1.5/SDXL/SD3/Flux 及视频、音频扩散模型
- 本地推理：CUDA/ROCm/DirectML，CPU 回退与 fp8/gguf 量化
- REST/WebSocket API 与 1000+ 社区节点包生态

## 适用场景

- 本地搭建图像/视频/音频生成工作流
- 通过 API 将生成流程集成到自动化脚本
- 分享可复现的工作流 JSON 给他人运行

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L18: ComfyUI is a graph editor for diffusion models. Instead of a form with twelve sliders, you get a
> L25: - 🎛 **Model support** — SD 1.5, SDXL, SD3, Flux, Chroma, video and audio diffusion models
> L30: - 🌐 **API** — `POST /prompt`, WebSocket progress events, `/history`, `/view`

## 星数曲线

```mermaid
xychart-beta
    title "PrivateInverter/ComfyUI 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 23 --> 231
    line [214, 213, 212, 208, 205, 198, 197, 196, 153, 152, 41, 40, 40]
```

2026-12-04 214 → 2027-01-01 40（-174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `91dde1299e9b` · [字段定义](../../DATASET.md)*
