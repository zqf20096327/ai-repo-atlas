# ashleykleynhans/stable-diffusion-docker

⭐ 76 · Shell · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/ashleykleynhans/stable-diffusion-docker) · 个人维护

**预装 Stable Diffusion WebUI/Kohya_ss/ComfyUI/InvokeAI 的 Docker 镜像**

面向需要在 GPU 环境（本地或 RunPod 云）运行 Stable Diffusion 工具链的用户，提供打包好的 Docker 镜像：内含 A1111 WebUI（附 ControlNet、After Detailer、Dreambooth、Deforum、ReActor 等扩展）、Kohya_ss 训练器、ComfyUI 与 InvokeAI，基于 Ubuntu 22.04 与 CUDA 12.8，附带 Jupyter Lab、code-server 与 TensorBoard。各应用分端口运行并输出独立日志文件；支持 SDXL，模型可从 Hugging Face 下载；镜像可自建（需 32GB 系统内存缓存模型），或通过作者的 RunPod 模板直接部署。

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

- 单镜像预装 A1111 WebUI、Kohya_ss、ComfyUI、InvokeAI 及多个扩展
- 提供 RunPod 部署模板与网络卷同步等环境变量配置
- 各应用独立端口与日志文件（webui.log/kohya_ss.log 等）
- 支持 SDXL 模型下载与缓存

## 适用场景

- 在 RunPod GPU 实例上一键部署 Stable Diffusion 绘图与训练环境
- 本地通过 Docker 同时运行 ComfyUI 与 Kohya_ss 训练
- 需要 ReActor 换脸、ControlNet 等扩展的 WebUI 使用者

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
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 75 --> 77
    line [76, 76]
```

2026-11-20 76 → 2026-12-19 76（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `87ad8aeedd47` · [字段定义](../../DATASET.md)*
