# ashleykleynhans/comfyui-docker

⭐ 60 · Shell · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/ashleykleynhans/comfyui-docker) · 个人维护

**为 ComfyUI 提供预装环境的 Docker 镜像**

提供包含 ComfyUI 的 Docker 镜像，预装 Ubuntu 22.04、Python、Torch、CUDA、Jupyter Lab、code-server 等组件，覆盖 CUDA 12.4 与 12.8 两类镜像变体以适配不同 GPU 型号（含 RTX 5090）。提供 RunPod 部署模板、本地 docker run 启动方式、端口映射表与环境变量（如 --lowvram 参数注入）。构建镜像需编辑 docker-bake.hcl，缓存模型要求至少 32GB 系统内存。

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

- 提供 CUDA 12.4/12.8 与 Python 3.11/3.12 的多种镜像变体
- 内置 ComfyUI、Jupyter Lab、code-server、rclone 等组件
- 提供 RunPod 一键部署模板
- 支持 EXTRA_ARGS 传入 ComfyUI 命令行参数

## 适用场景

- 在 RunPod 上快速部署带 ComfyUI 的 GPU 容器
- 本地 NVIDIA GPU 上以容器方式运行 ComfyUI
- 为不同 GPU 型号选择对应 CUDA 版本的镜像

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker image for ComfyUI: The most powerful and modular stable diffusion GUI, api and backend with a graph/nodes i
> L39: This image is designed to work on RunPod.

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/comfyui-docker 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-12-06"]
    y-axis "stars" 59 --> 62
    line [61, 60, 60]
```

2026-11-06 61 → 2026-12-06 60（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cc9b9f964e0b` · [字段定义](../../DATASET.md)*
