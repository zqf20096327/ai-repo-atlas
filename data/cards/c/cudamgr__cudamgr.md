# cudamgr/cudamgr

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/cudamgr/cudamgr) · [官网](https://cudamgr.github.io) · 个人维护

**免 root 安装、固定与切换多个 CUDA toolkit 版本的命令行工具**

面向需要在同一台机器上维护不同 CUDA 版本的开发者：从 NVIDIA 官方 redistributable 下载指定版本的 toolkit，解包到 ~/.cudamgr/versions 下，通过 shell hook 在 cd 时按目录的 .cuda-version 文件自动切换 CUDA_HOME/PATH 等环境变量。全程无需 root、不写入系统目录，每次下载做 SHA256 校验，提供 doctor 命令在下载前检查 GPU 与驱动兼容性，支持 Windows 与 Linux x86_64，发布为单一静态二进制（Rust 编写）。另支持向 toolkit 安装 cuDNN，以及 --json 机器可读输出供 CI 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免 root、单目录安装，按项目用 .cuda-version 固定版本
- doctor 命令在下载前检查驱动支持的最高 CUDA 版本
- 每次下载对照 NVIDIA manifest 做 SHA256 校验
- cuDNN 安装子命令与 --json 机器可读输出

## 适用场景

- 两个项目分别依赖 CUDA 11.8 和 12.6，需要随时切换
- 没有 sudo 权限的服务器上安装 CUDA toolkit
- CI 流水线中按脚本自动安装指定 CUDA 版本

## 场景标签

 · 领域:开发工具/GPU 环境管理

## 证据(README 行号)

> L9: Your machine has one `nvcc`. Your projects want different ones. CudaMgr downloads NVIDIA's official
> L61: |`cudamgr doctor`|Check GPU, driver, compiler and disk; tells you the newest CUDA your driver supports|
> L92: PyTorch, TensorFlow and JAX all need cuDNN, and NVIDIA ships it outside the CUDA

## 星数曲线

```mermaid
xychart-beta
    title "cudamgr/cudamgr 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-24"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-20 13 → 2026-12-24 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `45a2c71d2772` · [字段定义](../../DATASET.md)*
