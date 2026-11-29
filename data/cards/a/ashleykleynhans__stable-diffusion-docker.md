# ashleykleynhans/stable-diffusion-docker

⭐ 76 · Shell · GPL-3.0 · 推送 2026-11-19 · [GitHub](https://github.com/ashleykleynhans/stable-diffusion-docker) · 个人维护

**为 GPU 环境打包 Stable Diffusion 多套 WebUI 的 Docker 镜像**

提供包含 A1111 Stable Diffusion Web UI、Kohya_ss、ComfyUI 与 InvokeAI 的 Docker 镜像，预装 ControlNet、After Detailer、Dreambooth、Deforum、ReActor 等扩展及 SDXL 模型缓存，基于 Ubuntu 22.04/CUDA 12.4/Python 3.11 构建，附 Jupyter Lab 与 code-server。设计用于 RunPod 部署，也可本地以 docker run 运行；各服务通过不同端口访问并提供日志文件。构建镜像时为缓存模型需至少 32GB 系统内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个镜像集成 A1111 WebUI、Kohya_ss、ComfyUI、InvokeAI 四套界面
- 预装 ControlNet、After Detailer、Dreambooth、Deforum、ReActor 等扩展
- 支持 SDXL 模型，镜像内预缓存模型文件
- 提供 RunPod 模板一键部署与多端口服务布局

## 适用场景

- 在 RunPod GPU 实例上快速启动 Stable Diffusion 训练与出图环境
- 本地 NVIDIA GPU 上用 Docker 运行多套 SD WebUI
- 通过 Kohya_ss 容器进行模型微调训练

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker image for A1111 Stable Diffusion Web UI, Kohya_ss, ComfyUI and InvokeAI
> L15: * CUDA 12.4
> L52: This image is designed to work on RunPod.

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/stable-diffusion-docker 星数(近 3 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-29"]
    y-axis "stars" 75 --> 78
    line [77, 76, 76]
```

2026-10-27 77 → 2026-11-29 76（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7876fff65842` · [字段定义](../../DATASET.md)*
