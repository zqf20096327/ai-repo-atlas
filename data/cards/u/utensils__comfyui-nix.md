# utensils/comfyui-nix

⭐ 180 · Nix · MIT · 推送 2027-01-01 · [GitHub](https://github.com/utensils/comfyui-nix) · [官网](https://flakehub.com/flake/utensils/comfyui) · 个人维护

**以 Nix flake 声明式安装运行 ComfyUI 及精选自定义节点**

将 ComfyUI（Python 3.13/3.12）及其依赖固化为可复现的 Nix 包，一条 nix run 命令即可在 macOS（Apple Silicon）或 Linux 上启动，支持 CUDA/ROCm/XPU 三类 GPU 后端（预构建 PyTorch wheel，CUDA 覆盖 Turing 至 Blackwell 架构）。内置 NixOS module 可作为系统服务声明式运行；通过 PEP 405 venv 在 Nix store 之外安装自定义节点的可变依赖以保持 flake 纯净；捆绑 Model Downloader、Impact Pack、rgthree、GGUF、LTXVideo 等自定义节点。面向 Nix/NixOS 用户解决 pip 手工依赖管理在声明式系统中难以集成的问题。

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

- nix run 一条命令启动 ComfyUI，依赖锁定、可复现构建
- 提供 #cuda/#rocm/#xpu 三种 GPU 后端包，使用预构建 PyTorch wheel 加速安装
- NixOS module 声明式配置，可将 ComfyUI 作为 systemd 服务运行
- 捆绑多个自定义节点，含异步 Model Downloader（WebSocket 进度、REST API）

## 适用场景

- 在 NixOS 上以声明式方式安装并作为系统服务运行 ComfyUI
- 避免 pip 与系统 Python 环境冲突地部署 ComfyUI
- 在 NVIDIA/AMD/Intel GPU 上分别选择对应后端包运行图像生成
- 开箱即用一套精选自定义节点（SAM 检测分割、GGUF 量化、LTX 视频生成等）

## 场景标签

`图像生成` `视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L9: A slightly opinionated, pure Nix flake for [ComfyUI] with Python 3.13 (3.12 on macOS) and curated custom nodes. Supp
> L155: - **NixOS compatibility**: A first-class option for NixOS users who previously had no clean way to run ComfyUI
> L158: - **Declarative configuration**: NixOS module for running ComfyUI as a system service with declarative custom node

## 星数曲线

```mermaid
xychart-beta
    title "utensils/comfyui-nix 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 177 --> 181
    line [178, 179, 178, 179, 178, 179, 180, 179, 180, 180]
```

2026-12-04 178 → 2027-01-02 180（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `9baf21dc545b` · [字段定义](../../DATASET.md)*
