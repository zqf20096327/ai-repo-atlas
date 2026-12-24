# ashleykleynhans/stable-diffusion-docker

⭐ 76 · Shell · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/ashleykleynhans/stable-diffusion-docker) · 个人维护

**预装 Stable Diffusion 多款 WebUI 与训练工具的 Docker 镜像**

一个将 Stable Diffusion 相关工具打包为 Docker 镜像的项目，镜像内预装 A1111 WebUI、ComfyUI、Kohya_ss、InvokeAI 及 ControlNet、After Detailer、Dreambooth、Deforum、ReActor 等扩展，基于 Ubuntu 22.04 与 CUDA 12.8。各应用通过不同端口提供服务，支持环境变量配置、日志文件查看，并针对 RunPod 平台提供部署模板；也可本地通过 docker run 运行，构建镜像需自行 git clone 源码。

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

- 镜像内预装 A1111、ComfyUI、Kohya_ss、InvokeAI 四套应用及多个扩展
- 支持 SDXL，模型从 Hugging Face 下载
- 提供 RunPod 部署模板与 runpodctl 等配套工具
- 各应用分端口运行并提供日志文件

## 适用场景

- 在 RunPod GPU 实例上一键启动预配置的 Stable Diffusion 环境
- 本地 Docker 运行多个 SD WebUI 与训练工具
- 快速搭建包含 ControlNet、Dreambooth 等扩展的图像生成环境

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker image for A1111 Stable Diffusion Web UI, Kohya_ss, ComfyUI and InvokeAI
> L12: ## Installs
> L20: * [Automatic1111 Stable Diffusion Web UI](
> L37: * Kohya_ss v28.2.0
> L38: * ComfyUI v0.49.0

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/stable-diffusion-docker 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 75 --> 77
    line [76, 76]
```

2026-11-25 76 → 2026-12-24 76（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cac97257dafb` · [字段定义](../../DATASET.md)*
