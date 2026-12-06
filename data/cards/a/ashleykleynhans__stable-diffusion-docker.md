# ashleykleynhans/stable-diffusion-docker

⭐ 76 · Shell · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/ashleykleynhans/stable-diffusion-docker) · 个人维护

**给 Stable Diffusion 用户：预装多套 WebUI 与扩展的 Docker 镜像**

打包 Stable Diffusion 运行环境的 Docker 镜像，内含 A1111 WebUI、Kohya_ss、ComfyUI、InvokeAI 四套工具，预装 ControlNet、After Detailer、Dreambooth、Deforum、ReActor 等扩展，基础环境为 Ubuntu 22.04/CUDA 12.4/Python 3.11/Torch 2.6。面向在 RunPod 或本地 NVIDIA GPU 上运行图像生成与训练工具的用户。镜像需自行 git clone 后构建，本地运行需安装 NVIDIA CUDA 驱动，缓存模型需至少 32GB 系统内存。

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

- 一个镜像预装 A1111 WebUI、Kohya_ss、ComfyUI、InvokeAI 及十余个扩展
- 提供 RunPod 模板一键启动，并内置 runpodctl、Jupyter Lab、code-server、Tensorboard
- 支持 SDXL，README 提供模型下载命令
- 各服务日志独立落盘，可 tail 查看

## 适用场景

- 在 RunPod GPU 实例上一键启动预配置的 Stable Diffusion 环境
- 本地 NVIDIA GPU 上通过 Docker 运行 WebUI/ComfyUI/Kohya_ss
- 使用 ControlNet、ADetailer、Dreambooth 等扩展进行生成与训练

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker image for A1111 Stable Diffusion Web UI, Kohya_ss, ComfyUI and InvokeAI
> L52: This image is designed to work on RunPod.
> L97: docker run -d \

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/stable-diffusion-docker 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 75 --> 78
    line [77, 76, 76]
```

2026-11-06 77 → 2026-12-06 76（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6875882c279f` · [字段定义](../../DATASET.md)*
