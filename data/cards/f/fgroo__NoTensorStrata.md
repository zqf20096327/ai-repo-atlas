# fgroo/NoTensorStrata

⭐ 41 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/fgroo/NoTensorStrata) · 个人维护

**面向消费级 AMD RDNA2 GPU 的 LLM 本地推理工具**

Strata 的 fork，针对消费级 AMD RDNA2/RDNA1 显卡（如 RX 6800 16 GB）提供 llama.cpp 系推理配置与优化内核，支持 5 个指定模型家族（Qwen4-35B-A3B、Qwen3.8-Flash-Next、Muse Glimmer 1.5、NemoChonk、Inkling-2-Mini），内置 TheRock 10.4.0 自包含 HIP 运行时、rocBLAS 调优表、DFlash2 投机解码、NVFP4 KV cache、视频/图像输入，并给出 Linux 与 Windows 的基准数据与 setup 脚本。其他模型需克隆上游，本 fork 不携带。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 5 个模型家族，单张 16 GB RDNA2 显卡运行，附基准数据
- 自包含 TheRock 10.4.0 运行时，无需 /opt/rocm
- DFlash2 投机解码、NVFP4 KV cache、默认 256K 上下文与视频/图像输入
- 提供 notstrata 交互式安装、调优与 doctor 检查命令

## 适用场景

- 在 RX 6800 等 RDNA2 显卡上本地运行 MoE 模型
- Windows/Linux 下免编译部署预构建推理包
- 需要 200K 级长上下文与视觉/视频输入的本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Strata tuned for consumer AMD RDNA2 — very fast and fun, but still not very simple.
> L44: ./setup.sh --check        # ROCm/HIP packages - names what is missing, with install hints

## 星数曲线

```mermaid
xychart-beta
    title "fgroo/NoTensorStrata 星数(近 17 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 44
    line [5, 7, 11, 13, 14, 17, 18, 20, 24, 28, 29, 31, 35, 36, 39, 40, 41]
```

2026-12-13 5 → 2027-01-01 41（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `269ec055bf75` · [字段定义](../../DATASET.md)*
