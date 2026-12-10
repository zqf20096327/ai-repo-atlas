# ashleykleynhans/stable-diffusion-docker

⭐ 76 · Shell · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/ashleykleynhans/stable-diffusion-docker) · 个人维护

**打包 Stable Diffusion 多款 WebUI 与训练工具的 Docker 镜像**

一个预装多套 Stable Diffusion 工具的 Docker 镜像：包含 A1111 WebUI（含 ControlNet、After Detailer、Dreambooth、Deforum、ReActor 等扩展）、Kohya_ss 训练工具、ComfyUI（含 Manager）与 InvokeAI，支持 SDXL。镜像基于 Ubuntu 22.04 与 CUDA 12.8，附带 Jupyter Lab、code-server、Tensorboard 等辅助组件，可通过 RunPod 模板部署或本地 docker run 运行，README 还给出模型下载方法、端口映射、环境变量与日志查看方式。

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

- 单镜像预装 A1111 WebUI、Kohya_ss、ComfyUI、InvokeAI 四套工具及多款扩展
- 支持 SDXL 模型，README 提供模型下载步骤
- 提供 RunPod 模板一键部署与网络卷同步
- 各 WebUI 提供独立端口映射与日志文件

## 适用场景

- 在 RunPod 等 GPU 云上一键启动 Stable Diffusion 图像生成环境
- 本地用 Docker 运行多套 SD WebUI 进行对比使用
- 使用 Kohya_ss 进行模型训练

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker image for A1111 Stable Diffusion Web UI, Kohya_ss, ComfyUI and InvokeAI
> L52: This image is designed to work on RunPod.
> L97: docker run -d \

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/stable-diffusion-docker 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 75 --> 77
    line [76, 76]
```

2026-11-11 76 → 2026-12-10 76（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `fbecae14f538` · [字段定义](../../DATASET.md)*
