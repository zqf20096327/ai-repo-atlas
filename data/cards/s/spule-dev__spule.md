# spule-dev/spule

⭐ 11 · C++ · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/spule-dev/spule) · 个人维护

**面向 AMD Strix Halo 的独立 EXL3 本地推理引擎**

在 AMD Strix Halo（gfx1151, RDNA 3.5 UMA）上原生运行 EXL3 量化模型的推理引擎，支持单机 TP=1 与通过 USB4 RDMA 连接的双机 TP=2 张量并行。C++20/HIP 核心加 Rust 实现的 OpenAI 兼容服务器，运行时无需 Python、PyTorch 或 CUDA。提供交互式安装脚本完成 ROCm 安装、源码构建、模型下载与 systemd 用户服务配置；支持 MTP 投机解码、FP8 KV cache、两级前缀缓存与 Vision 输入。面向在 Strix Halo 硬件上部署大模型的本地推理用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生加载 EXL3 safetensors，gfx1151 定制 HIP 内核（ROCm 10.1/7.2.4）
- TP=2 双机 USB4 RDMA 张量并行（libibverbs + donnerkeule 驱动）
- MTP 投机解码与按需增长的 FP8 KV cache
- OpenAI 兼容服务器：SSE 流式、tool calls、reasoning_content、图像输入

## 适用场景

- 在 128 GB Strix Halo 机器上运行大容量 EXL3 量化模型
- 用两台 Strix Halo 机器通过 USB4 组建张量并行推理节点
- 为本地编码 Agent 提供 OpenAI 兼容的推理后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Standalone EXL3 inference engine for AMD Strix Halo (<code>gfx1151</code>, RDNA 3.5 UMA)
> L6: `spule` runs **EXL3** models natively on AMD Strix Halo, on **one machine (`TP=1`)** or on **two machines (`TP=2`)**
> L52: - **OpenAI-compatible server:** `/v1/chat/completions` with SSE streaming, tool calls, `reasoning_content`, `reason

## 星数曲线

```mermaid
xychart-beta
    title "spule-dev/spule 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-30 11 → 2026-12-31 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e6c17561c40b` · [字段定义](../../DATASET.md)*
