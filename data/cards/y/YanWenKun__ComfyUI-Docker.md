# YanWenKun/ComfyUI-Docker

⭐ 1,721 · Dockerfile · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/YanWenKun/ComfyUI-Docker) · [官网](https://hub.docker.com/r/yanwk/comfyui-boot) · 个人维护 · 中文 README

**用 Docker 运行 ComfyUI 的镜像与启动脚本仓库**

提供一组用于运行 ComfyUI（一个模块化内容创作 AI 引擎）的 Docker 镜像与 Dockerfile，发布于 Docker Hub。镜像按 GPU 架构与 CUDA 版本划分标签：slim 系列只含 ComfyUI 与 ComfyUI-Manager 及依赖，便于后续安装自定义节点；megapak 系列为含开发工具包与数十个自定义节点的一体化镜像；另提供 AMD ROCm、Intel XPU 与纯 CPU 镜像，以及使用开发版 PyTorch 的 nightly 镜像。README 给出目录挂载的快速启动脚本。采用木兰公共许可证第 2 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种镜像标签：slim（精简）与 megapak（含数十个自定义节点的一体化包）
- 覆盖 NVIDIA CUDA 12.6–13.4、AMD ROCm 6–10、Intel XPU 及纯 CPU 镜像
- 提供 nightly 镜像使用开发版 PyTorch 测试最新特性
- 发布于 Docker Hub（yanwk/comfyui-boot）

## 适用场景

- 在容器中快速部署 ComfyUI 而不污染宿主环境
- 为不同 NVIDIA/AMD/Intel GPU 选择对应 CUDA/ROCm/XPU 镜像
- 需要预装大量自定义节点的开箱即用环境

## 场景标签

 · 领域:AI 图像生成/部署工具

## 证据(README 行号)

> L1: # Docker images for ComfyUI
> L8: https://github.com/Comfy-Org/ComfyUI[ComfyUI] -
> L72: The `slim` images start with only ComfyUI and ComfyUI-Manager, yet include many dependencies to make future Custom 

## 星数曲线

```mermaid
xychart-beta
    title "YanWenKun/ComfyUI-Docker 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1707 --> 1722
    line [1708, 1709, 1710, 1711, 1713, 1714, 1715, 1717, 1718, 1719, 1721, 1721]
```

2026-12-02 1,708 → 2027-01-01 1,721（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `36b1487383a7` · [字段定义](../../DATASET.md)*
