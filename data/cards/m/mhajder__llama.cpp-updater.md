# mhajder/llama.cpp-updater

⭐ 19 · Shell · MIT · 推送 2026-12-07 · [GitHub](https://github.com/mhajder/llama.cpp-updater) · 个人维护

**一条命令更新 llama.cpp：下载 nightly 二进制或带 GPU 检测源码编译**

一个 Bash 脚本，用于安装和更新 llama.cpp：从 GitHub 最新 b[NUM] nightly release 下载 Linux/macOS（x64/ARM64）预编译二进制，Ubuntu 上可选用 Vulkan 变体；或从源码构建并自动检测 CUDA/Vulkan/OpenCL/Metal 加速。安装采用暂存后整体替换，按 manifest 清理旧文件，校验 sha256，可配置更新后等待 llama-server 空闲再重启。二进制下载路径依赖 curl/wget 与 tar；源码构建需 git、cmake、编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测 x64/ARM64 架构并选取对应 nightly 二进制
- 源码构建自动检测 CUDA/Vulkan/OpenCL/Metal 加速
- 暂存-替换安装与 manifest 记录，失败时恢复原安装
- 支持更新后按空闲状态延迟重启 llama-server

## 适用场景

- 本地跑 llama.cpp 时跟进最新 nightly 版本
- Ubuntu 上让脚本自动挑选可用的 Vulkan 构建
- 服务器上更新 llama.cpp 后不打断正在处理的请求

## 场景标签

 · 领域:本地 LLM 部署/工具链

## 证据(README 行号)

> L17: A powerful shell script that automatically downloads and updates llama.cpp binaries from the latest nightly GitHub 
> L19: Since v0.2.0 llama.cpp publishes both stable `vX.Y.Z` tags and per-commit `b[NUM]` nightly tags. Only the nightlies
> L38: - **Flexible build options**: Choose between fast binary downloads or optimized source builds with automatic GPU ac

## 星数曲线

```mermaid
xychart-beta
    title "mhajder/llama.cpp-updater 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-03 18 → 2027-01-01 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d1830b237155` · [字段定义](../../DATASET.md)*
