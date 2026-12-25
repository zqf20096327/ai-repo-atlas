# SyntheticAutonomicMind/ALICE

⭐ 19 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/SyntheticAutonomicMind/ALICE) · 个人维护

**本地图像与音频生成服务，带 Web 界面与 OpenAI 兼容 API**

ALICE 是一个 Python 服务，在本机运行 Stable Diffusion 图像生成与音频合成，提供 Web 管理界面、OpenAI 兼容 REST API 和模型下载管理器。模型权重从 CivitAI 或 HuggingFace 下载到本地加载，生成过程不上传云端。支持文本生成图像（SD 1.5/2.x/SDXL/FLUX）、图生图、文本生成音频（Stable Audio Open、MiniMax Music 3），图像与音频模型共享同一 GPU，通过 VRAM 感知上下文切换调度。安装途径包括 macOS launchctl、Linux systemd 一键脚本与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本生成图像（SD 1.5/2.x/SDXL/FLUX）与图生图，含调度器与参数控制
- 音频生成：Stable Audio Open 1.0 与 MiniMax Music 3 歌曲生成
- OpenAI 兼容 REST API 与会话认证、API key 管理
- 双后端架构：PyTorch（CUDA/ROCm/MPS）与 stable-diffusion.cpp（Vulkan）

## 适用场景

- 在自己的 GPU 上生图和做音乐，不按张/按曲付费
- 本地部署图像生成 API 供 SAM/CLIO 等客户端调用
- 通过 Web 界面搜索并一键下载 CivitAI/HuggingFace 模型并热切换

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A standalone local image and audio generation service with a web interface, OpenAI-compatible API, and native inte
> L15: ALICE is a Python service that runs Stable Diffusion image generation and audio synthesis on your hardware. It prov
> L30: - **Text-to-image** — SD 1.5, SD 2.x, SDXL, and FLUX models

## 星数曲线

```mermaid
xychart-beta
    title "SyntheticAutonomicMind/ALICE 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `a305de8e26e6` · [字段定义](../../DATASET.md)*
