# utensils/mold

⭐ 61 · Rust · MIT · 推送 2026-10-31 · [GitHub](https://github.com/utensils/mold) · [官网](https://utensils.io/mold/) · 组织维护

**本地 GPU 图像/视频生成 CLI：命令行与 Agent 调用生成媒体**

在自有 GPU 上运行扩散模型生成图像、视频、音频与 3D 资产的 Rust 工具，提供 CLI、桌面应用、Web Studio、iOS/Android 伴侣应用、Discord bot 与 REST/SSE API，均基于同一引擎。支持 FLUX.1、Stable Diffusion、Qwen-Image、Wan、Hunyuan3D 等模型，覆盖文生图、编辑、inpainting、ControlNet、LoRA、文生视频/音频与图生 3D 网格。模型首次使用时自动下载，生成结果连同 prompt、seed 等元数据本地保存。本地 GPU 生成需 CUDA（Linux）或 Metal（macOS），Windows 发布版为 CPU/远程主机专用；另可连接远程 GPU 主机路由任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、桌面、Web、移动端与 REST/SSE API 共用同一生成引擎
- 支持 CUDA 与 Apple Silicon Metal 后端，无 NVIDIA GPU 时安装 GPU-free CLI
- 图像/视频/音频/3D 生成，含 ControlNet、LoRA、量化 tier 与 PBR 材质
- 可连接本地、LAN、Tailscale、RunPod 主机并合并 Library

## 适用场景

- 在本地 GPU 上用命令行批量生成图像与视频
- 通过 MCP/REST API 让脚本或 Agent 调用图像生成
- 在多台机器间路由生成任务并统一管理产出库
- 从单张图生成 3D 网格并导出 OBJ/STL/PLY

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L11: Local AI image and video generation on your own GPU. Mold supports NVIDIA CUDA
> L91: - **Models:** FLUX.1, Flux.2, Stable Diffusion, Z-Image, Qwen-Image,
> L120: - **Images:** text-to-image, image editing, inpainting, ControlNet, LoRA,

## 星数曲线

```mermaid
xychart-beta
    title "utensils/mold 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 57 --> 63
    line [58, 59, 60, 61, 62, 61, 61]
```

2026-11-27 58 → 2026-12-26 61（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `4de20295ccb3` · [字段定义](../../DATASET.md)*
