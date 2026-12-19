# ildargiv/basalt-3060-12gb

⭐ 35 · C++ · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ildargiv/basalt-3060-12gb) · [官网](https://ildargiv.github.io/basalt-3060-12gb/) · 个人维护

**在单张 RTX 3060 12GB 上本地运行 35B MoE 模型的 Basalt 分支**

Basalt 推理引擎的 MIT 许可分叉，针对单张 RTX 3060 12GB（sm_86）与 32GB 内存的 Windows 环境做原生构建，附带 Qwen4 转换脚本、单卡配置与基准脚本。通过 MTP 投机解码（--spec 2）运行 Qwen4-35B-A3B Q4_K_M，解码时 39% 专家驻留 VRAM、61% 驻留内存、0% 从 SSD 读取。限制：32K prefill 可能触发 32GB 下的内存保护、CPU 仅 AVX2、基础包不含 MTP drafter、自建二进制慢于官方发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单卡 RTX 3060 12GB 运行 35B MoE，MTP 下解码 56.1/83.6/61.3 tok/s
- 解码期间 0% 专家从 SSD 读取（39% VRAM + 61% RAM）
- 提供原生 Windows 构建脚本、Qwen4 转换器与 32GB 内存单卡配置
- 社区 bench 矩阵收集不同 GPU/RAM/spec 组合的实测数据

## 适用场景

- 在 12GB 显存的 Ampere 显卡上本地跑 35B 级 MoE 模型
- 复现或提交不同硬件组合的推理基准数据
- Windows 上从源码构建 sm_86 推理引擎并转换 Qwen4 权重

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Short answer:** this is a turnkey, MIT-licensed fork of the Basalt
> L13: - **Engine:** Basalt 0.6.2, self-built with MSVC 19.44 and CUDA 13.0.48 for `sm_86`.
> L119: - You want a **35B MoE** model locally on Windows, not just 7B–14B.

## 星数曲线

```mermaid
xychart-beta
    title "ildargiv/basalt-3060-12gb 星数(近 11 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1 --> 38
    line [4, 9, 10, 16, 18, 24, 27, 30, 34, 35, 35]
```

2026-12-06 4 → 2026-12-19 35（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `15a00b1a1412` · [字段定义](../../DATASET.md)*
