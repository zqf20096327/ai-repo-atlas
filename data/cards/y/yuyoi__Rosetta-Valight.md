# yuyoi/Rosetta-Valight

⭐ 8 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yuyoi/Rosetta-Valight) · [官网](https://yuyoi.github.io/Rosetta-Valight/) · 个人维护

**为 AMD RX470/580 矿卡加速 llama.cpp 推理的 Vulkan 内核补丁**

一组 Vulkan compute 内核加小型钩子，通过补丁脚本注入 llama.cpp 的 Vulkan 后端，使 Polaris（RX 470/480/570/580, gfx803）矿卡运行本地 LLM 时提高 tokens/s，且困惑度与原版一致。同一补丁也适用于 stable-diffusion.cpp 与 trellis.cpp（图生 3D）。依赖 Linux + Mesa RADV 与 glslc，需自行编译被补丁的工程；仅 RX 470 经实测，prompt 处理仍显著慢于带 tensor core 的卡。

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

- 针对 q4_K/q6_K/IQ3_S 权重的 Vulkan matvec/GEMM/flash-attention 内核
- 同一补丁脚本可用于 llama.cpp、stable-diffusion.cpp、trellis.cpp
- 通过环境变量逐项回退到原版 kernel（int8/MoE/IQ3/FA 等）
- 提供 ab_test.sh 与独立 CPU 参考校验工具

## 适用场景

- 用二手矿卡组多卡跑本地 LLM 推理
- 在 Polaris 卡上加速 Stable Diffusion 图像生成
- 图生 3D（TRELLIS.2/Pixal3D）流程提速

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # Rosetta Valight: faster llama.cpp on AMD RX 470 / RX 580 mining cards (Polaris, Vulkan)
> L5: **Valight** makes llama.cpp run much faster on **RX 470 / 480 / 570 / 580 (Polaris)** cards, the 8 GB mining cards t
> L80: ## Use it

## 星数曲线

```mermaid
xychart-beta
    title "yuyoi/Rosetta-Valight 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 4, 5, 6, 7, 8, 8]
```

2026-12-10 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `081279f35b36` · [字段定义](../../DATASET.md)*
