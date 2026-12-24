# ronitgupta138/Aero-Linux

⭐ 76 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ronitgupta138/Aero-Linux) · [官网](https://ronitgupta138.github.io/Aero-Linux/) · 个人维护

**面向开发者的轻量 Linux 发行版，含一键本地 LLM 功能**

基于 Debian 的 Linux 发行版，主打低空闲内存占用（标称 312MB）、动态 zRAM ZSTD 内存压缩、双桌面布局（Windows 风格任务栏与 Sway 平铺模式）、59 个原生 GTK3 图形管理工具，以及覆盖硬件诊断、电源管理、防火墙等的 aero CLI。AI 部分为 `aero ai` 子命令与 Local AI Studio 图形工具：通过 Ollama 与 Docker 一键运行本地模型（如 deepseek-r1:8b），并自动配置 NVIDIA CUDA / AMD ROCm。提供安装脚本与本地构建 Live ISO 的流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- aero ai 一键通过 Ollama/Docker 运行本地模型，自动配置 CUDA/ROCm
- zRAM ZSTD 内存压缩引擎与标称 312MB 空闲内存占用
- 59 个 GTK3 零终端图形管理工具
- 双桌面布局：Windows 风格模式与 Sway 平铺模式

## 适用场景

- 想要低内存占用、面向开发者工作流的 Linux 桌面环境
- 在本机一键跑本地 LLM 并管理模型
- 不使用终端即可完成系统管理、网络、备份等日常操作

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: ### **The Ultra-Lean AI & High-Performance Developer Operating System**
> L29: *Engineered for systems programmers, backend engineers, and local AI builders. Sub-350MB idle footprint, dynamic in
> L64: ### 3. 🤖 Native Local AI Stack (`aero ai`)
> L65: 1-click local model serving with Ollama and Docker. Running `aero ai run deepseek-r1:8b` serves local reasoning mod

## 星数曲线

```mermaid
xychart-beta
    title "ronitgupta138/Aero-Linux 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-23", "2026-12-24"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 76]
```

2026-11-25 74 → 2026-12-24 76（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `682a7e97f871` · [字段定义](../../DATASET.md)*
