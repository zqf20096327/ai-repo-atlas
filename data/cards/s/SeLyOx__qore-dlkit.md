# SeLyOx/qore-dlkit

⭐ 3 · Shell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/SeLyOx/qore-dlkit) · [官网](https://selyox.github.io/qore-dlkit/) · 个人维护

**Ubuntu 上一键安装 NVIDIA 驱动、CUDA 与 PyTorch/TensorFlow/JAX**

面向 Ubuntu 22.04/24.04/26.04 的深度学习环境安装器：检测 GPU 后自动选择匹配的 NVIDIA 驱动与框架版本，从官方源（NVIDIA apt 仓库、Ubuntu archive、PyPI、download.pytorch.org）安装 PyTorch、TensorFlow、JAX、CUDA toolkit 及 JupyterLab、NCCL、cuDNN 等组件，并提供 `qore-dlkit check` 在每块 GPU 上做训练验证、`rollback` 回滚。自述为 Lambda Stack 的免费替代。仅适配 x86_64 + NVIDIA GPU，需要 30 GB 空间；会替换现有驱动，当前为 pre-release。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 交互式选择安装组件（CUDA/PyTorch/TensorFlow/JAX/Docker GPU 支持）
- qore-dlkit check 在每块 GPU 上执行短训练验证
- qore-dlkit rollback 回滚 Python 包，驱动经 apt 获得长期分支修复
- 仅使用官方源，无第三方 apt 仓库

## 适用场景

- 在一台 Ubuntu 工作站上一次装齐深度学习驱动与三大框架
- 替换 Lambda Stack 并获得可回滚的更新方式
- 配置多 GPU（NCCL/Fabric Manager）或 Docker GPU 环境

## 场景标签

 · 领域:深度学习环境/系统工具

## 证据(README 行号)

> L12: Qore Deep Learning Kit sets up an Ubuntu computer for deep learning. It looks at the GPU, picks the driver and vers
> L26: wget -nv -O- https://raw.githubusercontent.com/SeLyOx/qore-dlkit/main/install-qore-dlkit.sh | bash
> L120: ||Lambda Stack|Qore Deep Learning Kit 2026.12|

## 星数曲线

```mermaid
xychart-beta
    title "SeLyOx/qore-dlkit 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `52075e253318` · [字段定义](../../DATASET.md)*
