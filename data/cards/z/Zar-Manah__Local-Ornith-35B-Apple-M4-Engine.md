# Zar-Manah/Local-Ornith-35B-Apple-M4-Engine

⭐ 3 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Zar-Manah/Local-Ornith-35B-Apple-M4-Engine) · 个人维护

**在16GB Apple M4/M5上本地运行35B MoE模型的推理引擎**

面向 Apple Silicon 的本地 LLM 推理引擎，目标是让约 16.5GB 的 35B MoE 模型（1.62GB 常驻 backbone + 14.91GB 稀疏专家）在 16GB 统一内存 M4/M5 设备上运行：专家权重经 NVMe mmap + 异步 I/O 按需流式读取，避免 Metal VRAM 争用与 swap。零依赖 C++20 实现（ggml-free），读取 GGUF 格式，提供交互式 chat 模式与 OpenAI 兼容 HTTP/SSE server，含内置量化自检。仅覆盖 macOS ARM64（M1–M5）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU + NVMe SSD 流式读取稀疏专家，仅常驻 1.62GB backbone，声明零 swap
- OpenAI 兼容 /v1/chat/completions HTTP/SSE server 与终端 chat 模式
- KV + DeltaNet 前缀缓存跨多轮会话避免重算，最长 131,072 上下文
- 零依赖 C++20（~421KB 二进制），内置 --verify-quant 量化对齐自检

## 适用场景

- 在 16GB M4 MacBook 上本地运行 35B MoE 模型做推理
- 本地起 OpenAI 兼容 API 供其他工具接入
- 离线/隐私场景下全程本地执行推理与工具调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: **The world's best engine for running 35B MoE models (`Ornith-1.5-35B-A3B` / `Qwen3.5-MoE`) locally on 16 GB unified
> L10: A ~16.5 GB 35B Mixture-of-Experts model (`1.62 GB` hot backbone + `14.91 GB` sparse experts across 256 experts, top
> L110: * `--server --port <N>`: OpenAI `/v1/chat/completions` and `/v1/completions` HTTP/SSE server (`--separate-reasonin

## 星数曲线

```mermaid
xychart-beta
    title "Zar-Manah/Local-Ornith-35B-Apple-M4-Engine 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a6d6e6a6b2c5` · [字段定义](../../DATASET.md)*
