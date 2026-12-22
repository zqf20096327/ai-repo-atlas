# YanWenKun/ComfyUI-Docker

⭐ 1,717 · Dockerfile · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/YanWenKun/ComfyUI-Docker) · [官网](https://hub.docker.com/r/yanwk/comfyui-boot) · 个人维护 · 中文 README

**为 ComfyUI 提供 Docker 镜像与启动脚本的容器化方案**

该仓库提供运行 ComfyUI（模块化内容创作引擎）的 Docker 镜像，按 GPU 架构与 CUDA 版本划分多个镜像标签：面向 NVIDIA GPU 的 slim（仅含 ComfyUI 与 ComfyUI-Manager，预装依赖便于后续装自定义节点）与 megapak（一体化打包开发套件与数十个自定义节点插件）两类，另有 nightly 测试版、AMD ROCm、Intel XPU 及纯 CPU 镜像；给出目录初始化的快速启动命令，并附 CUDA 与 GPU 架构的兼容对照表，采用木兰公共许可证第 2 版。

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

- 按 CUDA/ROCm/XPU/CPU 划分多种镜像标签
- megapak 镜像一体化打包开发套件与数十个自定义节点
- slim 镜像预装依赖以简化后续自定义节点安装
- 提供 GPU 架构与 CUDA 版本兼容对照表

## 适用场景

- 在 NVIDIA/AMD/Intel GPU 环境下以容器方式运行 ComfyUI
- 快速部署开箱即含大量插件的 ComfyUI 一体化环境
- 在不同 CUDA 版本的显卡上选择匹配的镜像标签

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # Docker images for ComfyUI
> L8: https://github.com/Comfy-Org/ComfyUI[ComfyUI] -
> L9: a modular AI engine for content creation.

## 星数曲线

```mermaid
xychart-beta
    title "YanWenKun/ComfyUI-Docker 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1699 --> 1718
    line [1700, 1701, 1703, 1704, 1703, 1705, 1708, 1709, 1710, 1711, 1713, 1714, 1715, 1717, 1717]
```

2026-11-23 1,700 → 2026-12-22 1,717（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f6bca25fdd56` · [字段定义](../../DATASET.md)*
