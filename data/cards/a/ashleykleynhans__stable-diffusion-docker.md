# ashleykleynhans/stable-diffusion-docker

⭐ 75 · Shell · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/ashleykleynhans/stable-diffusion-docker) · 个人维护

**预装 Stable Diffusion WebUI 等多种应用的 Docker 镜像**

提供打包了 A1111 Stable Diffusion Web UI（含 ControlNet、After Detailer、Dreambooth、Deforum、ReActor 等扩展）、Kohya_ss、ComfyUI 和 InvokeAI 的 Docker 镜像，基于 Ubuntu 22.04 与 CUDA 12.8，支持 SDXL。镜像内含 Jupyter Lab、code-server 等辅助工具，为每个应用预设端口与日志文件路径，并设计为可在 RunPod 上通过自定义模板运行。本地运行需 NVIDIA GPU 与相应驱动；构建镜像缓存模型需要至少 32GB 系统内存。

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

- 一个镜像集成 A1111 WebUI（多个扩展）、Kohya_ss、ComfyUI 与 InvokeAI 四类应用
- 支持 SDXL，内置模型下载路径与 TensorBoard 日志配置
- 为各应用分配独立端口并提供日志文件，可通过环境变量调整行为
- 提供 RunPod 自定义模板一键部署

## 适用场景

- 在本地 NVIDIA GPU 机器上通过 Docker 运行多个 Stable Diffusion 相关应用
- 在 RunPod 云 GPU 上快速启动 SD WebUI、ComfyUI 或 Kohya_ss 训练环境
- 通过 Kohya_ss 进行 LoRA/Dreambooth 模型训练
- 使用 ControlNet、ADetailer、ReActor 等扩展进行图像生成与处理

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker image for A1111 Stable Diffusion Web UI, Kohya_ss, ComfyUI and InvokeAI
> L73: This image is designed to work on RunPod.

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/stable-diffusion-docker 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-28", "2026-12-31"]
    y-axis "stars" 74 --> 77
    line [76, 75, 75]
```

2026-12-01 76 → 2026-12-31 75（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d4b266bf3eb3` · [字段定义](../../DATASET.md)*
