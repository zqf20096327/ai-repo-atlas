# ashleykleynhans/comfyui-docker

⭐ 60 · Shell · GPL-3.0 · 推送 2026-11-19 · [GitHub](https://github.com/ashleykleynhans/comfyui-docker) · 个人维护

**预装 ComfyUI 的 Docker 镜像：简化部署运行**

为 ComfyUI 打包的 Docker 镜像，预装 CUDA 12.4/12.8 两种 CUDA、Python 3.11/3.12 共四个镜像变体，并内置 Jupyter Lab、code-server、runpodctl、rclone、CivitAI Downloader 等组件。主要面向 RunPod 云 GPU 平台提供部署模板，也支持本地通过 docker run 启动，映射 ComfyUI、Code Server、Jupyter Lab 等端口，提供 JUPYTER_LAB_PASSWORD、EXTRA_ARGS 等环境变量；构建镜像时需编辑 docker-bake.hcl 配置，缓存模型需至少 32GB 系统内存。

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

- 四个镜像变体：CUDA 12.4/12.8 与 Python 3.11/3.12 组合
- CUDA 12.8 变体针对 RTX 5090 GPU 类型，12.4 对应非 5090
- 镜像内置 Jupyter Lab、code-server、runpodctl、CivitAI Downloader 等组件
- 提供 RunPod 部署模板与本地 docker run 两种运行方式

## 适用场景

- 在 RunPod 上按 GPU 类型一键部署 ComfyUI 模板
- 本地用 Docker 运行 ComfyUI 而不手动装环境
- 需要 Python 3.11 兼容特定 ComfyUI 自定义节点时选择对应镜像

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker image for ComfyUI: The most powerful and modular stable diffusion GUI, api and backend with a graph/nodes i
> L39: This image is designed to work on RunPod.

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/comfyui-docker 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-10", "2026-11-29"]
    y-axis "stars" 59 --> 63
    line [61, 62, 61, 60, 60]
```

2026-10-27 61 → 2026-11-29 60（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `28279da15348` · [字段定义](../../DATASET.md)*
