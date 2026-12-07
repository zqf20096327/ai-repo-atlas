# Randozart/VITRIOL

⭐ 39 · C++ · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Randozart/VITRIOL) · 个人维护

**在老旧硬件上实验性运行 GGUF 模型的 llama.cpp 分支**

作者基于 llama.cpp 的实验性分叉，面向窄 PCIe 总线、无 AVX2 的 CPU 与过时 GPU 等受限硬件，支持将 MoE 专家权重保留在系统内存并按需搬运至 GPU、压缩 KV 缓存、跨重启保存会话状态、推测解码（含 MTP 与 DFlash）与 GPU 放置管理。附终端 TUI 仪表盘（吞吐、槽位与 VRAM 占用）与终端编码代理 Officina。README 明确声明仓库不稳定，属实验性项目。以源码构建方式在 Linux/CUDA 环境运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- MoE 专家权重留在系统内存并按需流式搬运至 GPU（host-RAM expert streaming）
- 稀疏 KV 缓存淘汰、TurboQuant 式 KV 压缩与提示状态持久化
- 多种推测解码：MTP、DFlash、HEAD2 等
- 内置 TUI 仪表盘与终端编码代理 Officina

## 适用场景

- 在没有 AVX2 的老旧台式机上运行 GGUF 大模型
- VRAM 不足以放下完整 MoE 模型时做专家权重流式推理
- 在本地推理服务上运行终端编码助手并查看实时推理速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: VITRIOL is my attempt at using every optimization possible to run modern AI models on old hardware that would have 
> L15: VITRIOL is an experimental fork of llama.cpp for running GGUF models on hardware with limited VRAM. If the weights 
> L50: Officina is the terminal coding agent developed in this repo. It works with upstream llama.cpp as well as VITRIOL. 

## 星数曲线

```mermaid
xychart-beta
    title "Randozart/VITRIOL 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-12-07"]
    y-axis "stars" 36 --> 40
    line [37, 39, 39]
```

2026-11-02 37 → 2026-12-07 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d9146ad53123` · [字段定义](../../DATASET.md)*
