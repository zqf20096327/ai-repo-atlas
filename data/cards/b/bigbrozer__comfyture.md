# bigbrozer/comfyture

⭐ 16 · Shell · MIT · 推送 2026-12-11 · [GitHub](https://github.com/bigbrozer/comfyture) · [官网](https://hub.docker.com/r/bigbrozer/comfyture) · 个人维护

**用 Docker 自托管 ComfyUI 并预装 20+ 扩展节点**

提供开箱即用的 Docker 镜像与 compose 编排，用于以 NVIDIA GPU 加速运行 ComfyUI，免去手动配置步骤。镜像预装 20+ 扩展（自定义节点），默认启用 Manager，支持 Flash Attention v2/v3 与 Triton，以非 root 运行且 UID/GID 可配置。需自行准备 NVIDIA runtime 的 Docker 环境并手动下载模型放入 ./data/models；Sage Attention 支持已移除待重构；项目仍处于开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Docker Compose 一条命令启动，默认启用 ComfyUI Manager
- NVIDIA CUDA 加速，支持 Flash Attention v2/v3 与 Triton
- 预装 20+ 扩展节点（ControlNet、视频插帧、修复、放大、分割等）
- 非 root 运行，UID/GID 可配置，数据目录持久化

## 适用场景

- 在自有 NVIDIA GPU 机器上自托管 ComfyUI 生图环境
- 跳过逐个安装自定义节点的流程，直接获得带常用扩展的 ComfyUI
- 通过 compose 配置与环境变量定制 ComfyUI 启动参数与存储路径

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Comfyture is a ready to use Docker image and compose stack designed to simplify running ComfyUI with NVIDIA GPU acce
> L17: * GPU-accelerated (Nvidia CUDA only).

## 星数曲线

```mermaid
xychart-beta
    title "bigbrozer/comfyture 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `141799dada89` · [字段定义](../../DATASET.md)*
