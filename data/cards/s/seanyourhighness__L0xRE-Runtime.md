# seanyourhighness/L0xRE-Runtime

⭐ 86 · Cuda · 推送 2026-12-30 · [GitHub](https://github.com/seanyourhighness/L0xRE-Runtime) · [官网](https://github.com/seanyourhighness/L0xRE-Runtime/releases/latest) · 个人维护

**在 NVIDIA RTX GPU 上本地运行 Qwen/Inkling 等模型并开放兼容 API**

面向消费级 NVIDIA RTX 30/40/50 系显卡的本地模型运行时与安装器：提供 Windows/Linux 一键安装脚本，内置多档量化模型档案（8-24 GB 显存分档）、DFlash2 推测解码、KV 前缀共享 fan-out 与按需视觉，启动 OpenAI 兼容服务器并附带内嵌 WebUI。依赖 CUDA 13.3 兼容驱动与至少 12 GB（或 8 GB 特定档案）显存；安装脚本会打包 CUDA 与编译器运行时，无需单独安装 CUDA Toolkit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows/Linux 安装器打包 CUDA 13.3 与编译器运行时，模型文件校验
- OpenAI 兼容服务器（127.0.0.1:8080/v1）带内嵌 WebUI
- KV-prefix-sharing fan-out 支持 2-50 并发槽位，共享前缀免重复预填充
- 512K/1M 上下文档案，提供 N/150 基准与量化对比报告

## 适用场景

- 在本地 RTX 显卡上离线运行大模型并接入自己的客户端
- 为一个长系统提示下并行发起多路请求的场景做前缀共享加速
- 按显存档位（8/12/16/24 GB）选择模型量化档案

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # L0xRE Runtime
> L3: Run **Qwen4-35B-A3B**, **Muse Glimmer 1.5 30B**, **Inkling 2 Mini**, and **Qwen3.8 27B** locally on your NVIDIA RTX 
> L46: Use an **RTX 30, 40 or 50 series GPU with at least 12 GB VRAM** (or 8 GB with `qwen4-8gb`) and a CUDA 13.3-compatib

## 星数曲线

```mermaid
xychart-beta
    title "seanyourhighness/L0xRE-Runtime 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 45 --> 89
    line [48, 51, 52, 53, 54, 64, 70, 73, 82, 86]
```

2026-12-14 48 → 2027-01-01 86（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8e41be341170` · [字段定义](../../DATASET.md)*
