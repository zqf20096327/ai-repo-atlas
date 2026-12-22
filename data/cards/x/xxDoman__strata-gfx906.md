# xxDoman/strata-gfx906

⭐ 40 · Shell · MIT · 推送 2026-11-22 · [GitHub](https://github.com/xxDoman/strata-gfx906) · [官网](https://hub.docker.com/r/xxdoman/strata-mi50) · 个人维护

**在 AMD MI50/MI60/Radeon VII 上通过 Docker 运行 Strata 推理引擎**

为 AMD gfx906（Vega 20）显卡预构建的 Strata MoE 推理引擎 Docker 镜像，内含引擎、服务器与 :8090 端口的浏览器配置器；镜像基于 ROCm 7.2.1，并将 gfx906 的 rocBLAS kernel 打包在内（官方 ROCm 镜像不含这些卡所需的 GEMM 代码）。模型不内置，由宿主机挂载。最新版 0.2.18.1 为 launcher 补丁，修复配置器保存时丢失视觉编码器（mmproj）导致容器重启后无法读图的问题（issue #4）。支持 qwen4exp 与 qwen35moe 模型家族，提供各版本镜像摘要与引擎二进制校验和。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预构建自包含 Docker 镜像（引擎+服务器+Web 配置器）
- 打包 gfx906 的 rocBLAS solution table 与 HIP kernel
- rocBLAS 调优表在 MI50 上针对 FP16 prompt 路径测量
- 0.2.18.1 修复容器重启后视觉编码器配置丢失

## 适用场景

- 在 MI50/MI60/Radeon VII 上本地运行 Qwen MoE 模型推理
- 通过 Web 配置器管理多模态（mmproj）模型配置
- 需要 rocBLAS 调优的 gfx906 构建以提升 prompt 处理速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Prebuilt, self-contained Docker image of the Strata MoE engine for AMD
> L14: **Cards:** AMD Instinct **MI50 / MI60** and **Radeon VII** (Vega 20, `gfx906`). The engine binary and its

## 星数曲线

```mermaid
xychart-beta
    title "xxDoman/strata-gfx906 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 29 --> 41
    line [30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 40]
```

2026-11-23 30 → 2026-12-22 40（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9759f88c61aa` · [字段定义](../../DATASET.md)*
