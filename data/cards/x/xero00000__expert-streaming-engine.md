# xero00000/expert-streaming-engine

⭐ 48 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xero00000/expert-streaming-engine) · [官网](https://github.com/xero00000/expert-streaming-engine/releases/latest) · 个人维护

**让消费级硬件本地运行超大 MoE 模型的推理引擎**

基于 ik_llama.cpp 与 llama.cpp 构建的本地推理引擎，将 GPU VRAM、系统内存与 NVMe SSD 组织为三层内存层级，用专家流式方式运行超出现有显存容量的 MoE 模型（README 称达 145 GiB）与百万 token 上下文，内置 KV 压缩、推测解码、多 GPU 分层与 Android 支持；随附 ESE Studio 桌面/移动控制端、Vane 编译器与训练/实验伴侣工具。面向已拥有消费级 NVIDIA GPU 的本地 AI 用户，README 未提供安装命令于可见窗口内（发布下载区在窗口外行）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层内存层级（VRAM/RAM/NVMe）专家流式运行超大 MoE 模型
- TurboKV/KVBits 等百万 token 上下文 KV 压缩机制
- 多 NVIDIA GPU 分层与 Android（Galaxy S25 Ultra）移动端运行
- ESE Studio（Tauri v2）Mission Control 监控与配置

## 适用场景

- 在 10 GB 显存的 RTX 3080 上本地运行数十 GiB 的 MoE 模型
- 本地处理超长上下文（数十万至上百万 token）的推理任务
- 在 Android 旗舰手机上流式运行量化大模型
- 多 GPU 不对称带宽的异构显卡环境下分配模型层

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: ESE — Bigger AI. Your Hardware. Stream 145 GiB MoE models and 1M-token contexts across GPU, RAM, and NVMe.
> L7: Built on `ik_llama.cpp` and `llama.cpp`, ESE turns heterogeneous consumer hardware into a unified CUDA-Graph-native 

## 星数曲线

```mermaid
xychart-beta
    title "xero00000/expert-streaming-engine 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 50
    line [21, 22, 25, 26, 29, 30, 31, 33, 35, 36, 37, 48, 48]
```

2026-12-02 21 → 2027-01-01 48（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b854e8ef79bf` · [字段定义](../../DATASET.md)*
