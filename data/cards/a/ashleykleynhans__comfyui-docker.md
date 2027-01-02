# ashleykleynhans/comfyui-docker

⭐ 62 · Shell · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/ashleykleynhans/comfyui-docker) · 个人维护

**为开发者在 RunPod/本地以 Docker 部署 ComfyUI 的镜像**

提供预装 ComfyUI 的 Docker 镜像，内置 CUDA/Torch/Python 环境组合（CUDA 12.4/12.8 × Python 3.11/3.12），并附带 Jupyter Lab、code-server、runpodctl、CivitAI Downloader 等配套工具。针对 RunPod 云 GPU 平台提供部署模板，区分 RTX 5090 与非 5090 GPU 对应的 CUDA 版本；也支持本地通过 docker run 启动，暴露 ComfyUI、Code Server、Jupyter Lab 等端口。构建镜像时缓存模型需至少 32GB 系统内存。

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

- 四种镜像变体覆盖 CUDA 12.4/12.8 与 Python 3.11/3.12 组合
- 提供 RunPod 一键部署模板，区分 RTX 5090 与非 5090 GPU
- 镜像内含 Jupyter Lab、code-server、rclone、CivitAI Downloader 等工具
- 支持通过 EXTRA_ARGS 传递 ComfyUI 命令行参数（如 --lowvram）

## 适用场景

- 在 RunPod 云 GPU 上快速部署 ComfyUI 环境
- 本地 NVIDIA GPU 环境下以容器方式运行 ComfyUI
- 按自定义节点需求选择 Python 3.11 或 3.12 镜像

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker image for ComfyUI: The most powerful and modular stable diffusion GUI, api and backend with a graph/nodes i
> L39: This image is designed to work on RunPod.
> L87: docker run -d \

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/comfyui-docker 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-12", "2027-01-01", "2027-01-02"]
    y-axis "stars" 59 --> 63
    line [60, 61, 62, 62]
```

2026-12-03 60 → 2027-01-02 62（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a55ba2812c66` · [字段定义](../../DATASET.md)*
