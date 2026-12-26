# utensils/comfyui-nix

⭐ 179 · Nix · MIT · 推送 2026-12-24 · [GitHub](https://github.com/utensils/comfyui-nix) · [官网](https://flakehub.com/flake/utensils/comfyui) · 个人维护

**以 Nix flake 打包运行 ComfyUI 的可复现环境**

一个用于运行 ComfyUI（Stable Diffusion 图像生成前端）的 Nix flake，提供 Python 3.13 环境与一批预置 custom nodes，通过 `nix run` 直接启动，支持 CUDA、ROCm 与 Intel XPU 三类 GPU 后端，使用预编译 PyTorch wheel 避免本机编译。提供 NixOS 模块可将 ComfyUI 声明式部署为系统服务；custom nodes 依赖装入数据目录下的 venv 以保持 Nix store 只读。捆绑节点包括 Model Downloader、Impact Pack、GGUF 量化支持、LTXVideo 视频生成、Florence2 视觉语言等。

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

- `nix run` 一条命令启动，支持 CUDA/ROCm/Intel XPU 后端
- 预编译 PyTorch wheel，无需数小时编译或 30-60GB 编译内存
- NixOS 声明式模块，可运行 ComfyUI 为 systemd 服务
- 捆绑 Model Downloader、GGUF、LTXVideo、Florence2 等 custom nodes

## 适用场景

- 在 NixOS 上以声明式方式运行 ComfyUI
- 在 Apple Silicon macOS 或 NVIDIA/AMD/Intel GPU 的 Linux 上复现部署 ComfyUI
- 作为系统服务托管 ComfyUI 并统一管理 custom nodes

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: A slightly opinionated, pure Nix flake for [ComfyUI] with Python 3.13 (3.12 on macOS) and curated custom nodes. Supp
> L16: nix run github:utensils/comfyui-nix -- --open
> L155: - **NixOS compatibility**: A first-class option for NixOS users who previously had no clean way to run ComfyUI

## 星数曲线

```mermaid
xychart-beta
    title "utensils/comfyui-nix 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 176 --> 181
    line [177, 178, 179, 178, 179, 178, 179, 180, 179, 179]
```

2026-11-27 177 → 2026-12-26 179（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `55c8319f16c2` · [字段定义](../../DATASET.md)*
