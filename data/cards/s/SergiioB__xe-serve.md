# SergiioB/xe-serve

⭐ 115 · C++ · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/SergiioB/xe-serve) · 个人维护

**面向 Intel Arc Xe2 GPU 的独立 LLM 推理引擎与 OpenAI 兼容服务器**

基于 C++20 直接写在 Intel Level Zero 上的推理引擎，针对 Intel Arc B570/B580 及 Arc Pro B50/B60/B65/B70 GPU，提供预编译 Xe2 内核包、mmap 加载与 Level-Zero replay graph。支持 XeBit 量化分层、INT8 KV cache、投机解码（MTP/DFlash/DSpark）、多 GPU 张量并行、视觉模型与低显存三级流式 offload。对外提供 HTTP/SSE 服务（/v1/chat/completions、/v1/messages 等端点），无需 Python、PyTorch。仅支持 Linux 原生运行，Windows 原生不支持，WSL2 为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制原生推理，无 Python/PyTorch 依赖
- 低显存与 16 GB RAM 机器的三级流式 offload（VRAM→RAM→NVMe）
- 投机解码：MTP、可选 DFlash-2、DSpark，与串行解码位一致
- 多 GPU 张量/流水线并行、并发服务与 Prefix Caching

## 适用场景

- 在 Intel Arc Xe2 显卡上本地部署并运行大模型推理服务
- 低显存或低内存机器上通过 offload 运行 MoE 模型
- 为 pi/claude/codex 等编码 agent 提供本地推理后端
- 对长上下文（128K–1M tokens）进行本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: xe-serve — Standalone C++20 Level-Zero Inference Engine for Intel Arc
> L11: **`xe-serve`** is a standalone C++20 inference engine written directly on Intel **Level-Zero** and custom 0-spill *
> L118: |**Serving**|`--serve` / `serve`|HTTP/SSE server (`/v1/chat/completions`, `/v1/messages`, `/v1/responses`, `/v1/ca

## 星数曲线

```mermaid
xychart-beta
    title "SergiioB/xe-serve 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 9 --> 124
    line [18, 25, 39, 56, 69, 78, 87, 95, 108, 115]
```

2026-12-06 18 → 2026-12-17 115（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `73e8e5ce7dc7` · [字段定义](../../DATASET.md)*
