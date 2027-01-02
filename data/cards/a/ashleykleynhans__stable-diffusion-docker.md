# ashleykleynhans/stable-diffusion-docker

⭐ 75 · Shell · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ashleykleynhans/stable-diffusion-docker) · 个人维护

**打包 Stable Diffusion WebUI 及训练/推理工具的 Docker 镜像**

提供预装多个 Stable Diffusion 相关应用的 Docker 镜像：镜像内置 Ubuntu 22.04、CUDA、Jupyter Lab、code-server，并安装 A1111 WebUI 及 ControlNet、ADetailer、Dreambooth、Deforum、ReActor 等扩展，另含 Kohya_ss 训练工具、ComfyUI 与 InvokeAI，支持 SDXL。镜像面向 RunPod 云平台提供部署模板，也可本地通过 docker run 运行；README 给出端口映射、环境变量与日志文件路径，构建镜像需编辑 docker-bake.hcl 且缓存模型需至少 32GB 系统内存。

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

- 一个镜像打包 A1111 WebUI、Kohya_ss、ComfyUI、InvokeAI 四个应用
- 预装 ControlNet、After Detailer、Dreambooth、Deforum、ReActor 等扩展
- 支持 SDXL，提供 RunPod 部署模板与本地 docker run 方式
- 各应用通过不同端口访问，日志文件可 tail 查看

## 适用场景

- 在 RunPod 云 GPU 上快速启动预配置的 Stable Diffusion 环境
- 本地用 Docker 运行带常用扩展的 SD WebUI
- 使用 Kohya_ss 进行模型训练
- 通过 ComfyUI 或 InvokeAI 生成图像

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker image for A1111 Stable Diffusion Web UI, Kohya_ss, ComfyUI and InvokeAI
> L20: * [Automatic1111 Stable Diffusion Web UI](
> L118: docker run -d \

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/stable-diffusion-docker 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-28", "2027-01-02"]
    y-axis "stars" 74 --> 77
    line [76, 75, 75]
```

2026-12-03 76 → 2027-01-02 75（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `28f5e1f770ff` · [字段定义](../../DATASET.md)*
