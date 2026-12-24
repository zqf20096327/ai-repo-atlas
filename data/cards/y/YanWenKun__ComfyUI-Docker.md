# YanWenKun/ComfyUI-Docker

⭐ 1,717 · Dockerfile · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/YanWenKun/ComfyUI-Docker) · [官网](https://hub.docker.com/r/yanwk/comfyui-boot) · 个人维护 · 中文 README

**为 ComfyUI 提供 Docker 容器镜像与启动配置**

为 ComfyUI（一个模块化的内容生成引擎）提供 Docker 镜像仓库，用户通过 docker run 命令挂载缓存与输出目录即可运行。镜像按后端与打包方式分多个标签：slim 版仅含 ComfyUI 与 ComfyUI-Manager 及依赖，megapak 版额外打包开发工具链与数十个自定义节点插件，另有 nightly 测试版与归档镜像。支持 NVIDIA GPU（CUDA 12.6–13.4）、AMD GPU（ROCm 6–10）、Intel GPU（XPU）及纯 CPU 运行，采用木兰公共许可证第 2 版。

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

- 提供按 CUDA/ROCm/XPU/CPU 区分的多个 Docker 镜像标签
- megapak 镜像内置开发套件与数十个自定义节点插件
- slim 镜像预装依赖，便于后续安装自定义节点
- 附 CUDA 版本与 GPU 架构兼容对照表

## 适用场景

- 用 Docker 在 NVIDIA/AMD/Intel GPU 上运行 ComfyUI
- 避免本地配置 CUDA 与 Python 环境
- 需要开箱即用的自定义节点插件集合时选 megapak 镜像

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker images for ComfyUI
> L8: https://github.com/Comfy-Org/ComfyUI[ComfyUI] -
> L9: a modular AI engine for content creation.

## 星数曲线

```mermaid
xychart-beta
    title "YanWenKun/ComfyUI-Docker 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-21", "2026-12-24"]
    y-axis "stars" 1700 --> 1718
    line [1701, 1703, 1704, 1703, 1705, 1708, 1709, 1710, 1711, 1713, 1714, 1715, 1717, 1717]
```

2026-11-25 1,701 → 2026-12-24 1,717（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e4701073e32d` · [字段定义](../../DATASET.md)*
