# buyddy/llama-mc

⭐ 11 · C++ · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/buyddy/llama-mc) · 个人维护

**在 Intel Mac 上同时用 NVIDIA CUDA 与 AMD Metal 运行本地 LLM**

基于 llama.cpp（v1.1.0 基线）的 fork，面向 Intel macOS（x86_64，不支持 Apple Silicon），使一台 Intel Mac 上的 NVIDIA CUDA GPU 与 AMD Metal GPU 在同一 llama.cpp server 中分层切分同一模型。提供 ZIP 包与 install.sh 安装脚本，输出 llama-server-mc 启动器；支持 Turbo4 KV cache、自动 MoE 专家放置、MTP 投机解码，并可作为 ToshLLM 的外部推理引擎。CUDA 需另行安装 intel-mac-cuda 内核扩展与固件服务。整体经 AI 辅助编码开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单模型跨 NVIDIA CUDA 与 AMD Metal GPU 分层切分，可混合多代 RTX 卡
- Turbo4 KV cache 与自动 MoE 专家放置/缓存
- 支持 MTP/dspark 投机解码草稿模型及设备选择
- ZIP 内含 RTX 30/40/50（sm_86/sm_89/sm_120a）三套 CUDA 插件

## 适用场景

- 在 Intel Mac（含 Hackintosh）上用 RTX 卡 + AMD eGPU 本地推理
- 将单个大模型按层切分到多块异构 GPU 上运行
- 把 llama-server-mc 接入 ToshLLM 作为外部推理引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # llama-mc (Run local LLMs on Intel Macs with both Metal and CUDA! Together!)
> L9: llama-mc targets **Intel macOS 14 or later (x86_64)** (tested on MacOS 15). Apple Silicon is NOT supported.
> L16: - **Run as ToshLLM's inference engine.** On an Intel Mac, point ToshLLM at the `llama-server-mc` launcher.

## 星数曲线

```mermaid
xychart-beta
    title "buyddy/llama-mc 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-22", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-10 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `8916d8c630b5` · [字段定义](../../DATASET.md)*
