# ashleykleynhans/comfyui-docker

⭐ 61 · Shell · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/ashleykleynhans/comfyui-docker) · 个人维护

**为 ComfyUI 提供 Docker 镜像与 RunPod 部署模板**

将 ComfyUI 打包为多个 Docker 镜像变体，按 CUDA 12.4/12.8 与 Python 3.11/3.12 组合区分，内置 ComfyUI v0.49.0、Jupyter Lab、code-server、rclone、CivitAI Downloader 等组件。主要面向 RunPod 云 GPU 平台提供部署模板，也可本地通过 docker run 启动；提供端口映射、环境变量（如 --lowvram 等额外参数）与日志文件路径说明。自建镜像需编辑 docker-bake.hcl 并缓存模型，模型缓存要求至少 32GB 系统内存。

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

- 4 个镜像变体覆盖 CUDA 12.4/12.8 × Python 3.11/3.12 组合
- 内置 Jupyter Lab、code-server、runpodctl、rclone、CivitAI Downloader 等工具
- 提供 RunPod 部署模板，区分 RTX 5090 与非 5090 GPU 类型
- 支持 --lowvram、--disable-xformers 等通过环境变量传入 ComfyUI 参数

## 适用场景

- 在 RunPod 上一键部署 ComfyUI 云端环境
- 本地用 Docker 运行带 NVIDIA GPU 的 ComfyUI
- 为 RTX 5090 选择 CUDA 12.8 镜像变体
- 使用 Jupyter Lab 或 code-server 进行远程开发

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker image for ComfyUI: The most powerful and modular stable diffusion GUI, api and backend with a graph/nodes i
> L26: * ComfyUI v0.49.0
> L39: This image is designed to work on RunPod.

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/comfyui-docker 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-24"]
    y-axis "stars" 59 --> 62
    line [60, 61, 61]
```

2026-11-25 60 → 2026-12-24 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cfdc90a38a59` · [字段定义](../../DATASET.md)*
