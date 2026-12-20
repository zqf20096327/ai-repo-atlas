# ashleykleynhans/stable-diffusion-docker

⭐ 76 · Shell · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/ashleykleynhans/stable-diffusion-docker) · 个人维护

**预装 A1111/Kohya/ComfyUI/InvokeAI 的 Stable Diffusion Docker 镜像**

提供打包了 Stable Diffusion 常用工具链的 Docker 镜像：内置 A1111 Web UI 1.10.1（含 ControlNet、After Detailer、Deforum、ReActor 等 12 个扩展）、Kohya_ss 训练工具、ComfyUI 与 InvokeAI，并附 Jupyter Lab、code-server 与 rclone 等辅助工具。镜像针对 RunPod 平台提供部署模板，也可通过 docker run 在本地 NVIDIA GPU 环境运行；构建镜像自缓存 SDXL 模型时需至少 32GB 系统内存。镜像基于 Ubuntu 22.04，CUDA 12.8，需 R570 以上 NVIDIA 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个镜像集成 A1111 WebUI、Kohya_ss、ComfyUI、InvokeAI 四套应用，分别以独立端口暴露
- 预装 ControlNet、After Detailer、Dreambooth、Deforum、ReActor 等多个扩展
- 提供 RunPod 部署模板，并内置 runpodctl、文件上传等配套工具
- 支持 SDXL，各应用日志以文件形式可通过 tail 查看

## 适用场景

- 在 RunPod 或本地 GPU 上一键启动 Stable Diffusion WebUI 与 ComfyUI
- 使用 Kohya_ss 进行模型训练而不自行配置 Python 环境
- 快速搭建含 ControlNet 与人脸修复扩展的图像生成环境

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker image for A1111 Stable Diffusion Web UI, Kohya_ss, ComfyUI and InvokeAI
> L71: This image is designed to work on RunPod.
> L116: docker run -d \

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/stable-diffusion-docker 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 75 --> 77
    line [76, 76]
```

2026-11-21 76 → 2026-12-20 76（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5bcd0f2773d2` · [字段定义](../../DATASET.md)*
