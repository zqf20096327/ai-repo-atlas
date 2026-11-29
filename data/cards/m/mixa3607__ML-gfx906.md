# mixa3607/ML-gfx906

⭐ 395 · C++ · MIT · 推送 2026-11-28 · [GitHub](https://github.com/mixa3607/ML-gfx906) · [官网](https://arkprojects.space/wiki/AMD_GFX906) · 个人维护

**为 AMD gfx906 GPU 提供 ML 软件预构建包**

面向 AMD gfx906 架构 GPU（Radeon VII / MI50 / MI60）的机器学习软件构建分发仓库，通过 APT 仓库与容器镜像提供 ROCm 及周边工具（ROCm、ROCm Toolkit、Validation Suite、Memory Tweak 等）、PyTorch、llama.cpp、ComfyUI、vLLM、Strata、Project Maya 等子项目的 deb/wheel/image 制品。附带 Vega20 遥测 Prometheus exporter 与 GPU 调优工具。文档注明 legacy 构建自 20260802001858 版本起不再受支持，部分子项目处于 Paused 或 Deprecated 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 apt 仓库分发 deb 制品，含 ROCm 全家桶与 GPU 调优/内存工具
- 提供 llama.cpp（含 CPU+RPC+ROCm+CUDA 多运行时镜像）、ComfyUI、PyTorch、vLLM 的预构建镜像
- Vega20 Metrics Exporter 导出 MI50/Vega 20 遥测到 Prometheus

## 适用场景

- 在 Radeon VII / MI50 / MI60 上运行 llama.cpp 推理
- 在 gfx906 GPU 上部署 PyTorch 与 ComfyUI
- 监控与调优 MI50/Vega 20 的显存时序与带宽

## 场景标签

 · 领域:AI 基础设施/硬件适配

## 证据(README 行号)

> L1: # ML software for deprecated GFX906 arch
> L35: |llama.cpp|llama.cpp|image|GitHub Actions Workflow Status|readme|
> L37: |ComfyUI|ComfyUI|image|GitHub Actions Workflow Status|readme|

## 星数曲线

```mermaid
xychart-beta
    title "mixa3607/ML-gfx906 星数(近 20 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 356 --> 398
    line [361, 362, 364, 365, 366, 359, 376, 380, 381, 382, 383, 384, 385, 388, 390, 391, 392, 393, 395, 395]
```

2026-10-27 361 → 2026-11-29 395（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `838ade7c8dab` · [字段定义](../../DATASET.md)*
