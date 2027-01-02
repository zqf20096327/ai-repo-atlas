# cudamgr/cudamgr

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/cudamgr/cudamgr) · [官网](https://cudamgr.github.io) · 组织维护

**免 root 安装、固定与切换 CUDA toolkit 版本的命令行工具**

CudaMgr 从 NVIDIA 官方渠道下载 CUDA redistributables，解包到用户目录 ~/.cudamgr/versions，支持按 shell 或按项目目录（.cuda-version）切换版本，全程无需 root。提供 doctor 驱动预检、SHA256 与签名校验、cuDNN 与 TensorRT 安装子命令、--json 机器可读输出及 GitHub CI 集成。Windows 与 Linux 双平台单二进制分发，静态 musl 构建，安装脚本无需 Rust 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免 root 安装与按项目 .cuda-version 固定切换
- 下载经 SHA256 校验，0.7.0 起发布签名可自行验证
- doctor 命令在下载前报告驱动支持的 CUDA 上限
- 子命令管理 cuDNN 与 TensorRT 的安装、移除与清单

## 适用场景

- 多个项目依赖不同 CUDA 版本时逐目录切换
- 在 CI 中用 --json 和 env --shell github 固定工具链
- 无法使用 sudo 或系统安装器的机器上配置 nvcc

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: **Install and switch between CUDA toolkit versions, no sudo, no 4.4 GB system installer, nothing installed outside y
> L10: Your machine has one `nvcc`. Your projects want different ones. CudaMgr downloads NVIDIA's official
> L109: |`cudamgr doctor`|Check GPU, driver, compiler and disk; tells you the newest CUDA your driver supports, and which 

## 星数曲线

```mermaid
xychart-beta
    title "cudamgr/cudamgr 星数(近 2 点)"
    x-axis ["2026-12-20", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-20 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `41037936271c` · [字段定义](../../DATASET.md)*
