# utensils/comfyui-nix

⭐ 179 · Nix · MIT · 推送 2026-12-16 · [GitHub](https://github.com/utensils/comfyui-nix) · [官网](https://flakehub.com/flake/utensils/comfyui) · 个人维护

**用 Nix 打包运行 ComfyUI 的 flake，含精选节点**

一个面向 Nix/NixOS 用户的 ComfyUI 打包方案：通过 nix run 一条命令启动图像/视频生成环境，提供 CUDA、ROCm、Intel XPU 三种 GPU 构建及 macOS Apple Silicon 支持，依赖使用预编译 PyTorch wheels。附带 NixOS module 可作为系统服务运行，内置若干精选自定义节点（SAM、GGUF、LTXVideo、Florence2 等）与自带异步模型下载节点；自定义节点额外 Python 依赖安装到运行时 venv 以保持 Nix store 只读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条 nix run 命令启动，提供 #cuda/#rocm/#xpu 三种 GPU 构建变体
- NixOS module 声明式配置，可作为 systemd 服务运行
- 内置精选自定义节点：SAM/SAM2、GGUF 量化、LTXVideo、Florence2、MMAudio 等
- 自带异步模型下载节点，提供 WebSocket 进度的 API 端点

## 适用场景

- 在 NixOS 上以声明式方式运行 ComfyUI
- 不同 NVIDIA/AMD/Intel GPU 机器上复现一致的图像生成环境
- 开箱即用获得 SAM 分割、GGUF 量化、视频生成等节点组合

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L9: A slightly opinionated, pure Nix flake for [ComfyUI] with Python 3.13 (3.12 on macOS) and curated custom nodes. Supp
> L155: - **NixOS compatibility**: A first-class option for NixOS users who previously had no clean way to run ComfyUI
> L158: - **Declarative configuration**: NixOS module for running ComfyUI as a system service with declarative custom node

## 星数曲线

```mermaid
xychart-beta
    title "utensils/comfyui-nix 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-25", "2026-11-30", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 173 --> 180
    line [174, 175, 177, 178, 179, 178, 179, 178, 179]
```

2026-11-19 174 → 2026-12-18 179（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `b101a1888a29` · [字段定义](../../DATASET.md)*
