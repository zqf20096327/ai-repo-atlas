# drakestapleton/omega-helix

⭐ 4 · Shell · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/drakestapleton/omega-helix) · 个人维护

**零 CUDA 依赖的 LLM 训练与推理引擎，运行于 Blackwell 硬件**

以单静态二进制发布的 LLM 训练/专用化/推理引擎，包含 BPE tokenizer、transformer 预训练、BF16/NVFP4 GPU kernel、DNA 风格 Merkle 专用链、KV 缓存采样与 OpenAI 兼容 HTTP server。核心机制为 AlphaZero 式自博弈验证回路：spec→.om→二进制遥测→Lean 4 证明→负控变体清除。用户需 Python 3 + omc 编译引擎；README 提供硬件边界披露表，标注 PROVEN/EMULATED/NOT_RUN/MISSING 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态二进制，声明零 CUDA/cuBLAS/PyTorch/C/libc 依赖
- 通过 Linux 内核模块 raw ioctl 直接访问 GPU，经 open 内核模块与 GSP firmware
- 提供 30 秒 CPU 验证脚本与 5 分钟复现脚本，输出带 SHA-256 回执
- OpenAI 兼容 HTTP server 与 GGUF/Safetensors 交换测试

## 适用场景

- 在 DGX Spark GB10 上以无 CUDA 用户态栈训练 LLM
- 用带负控与 Lean 4 证明的流程复现训练结果
- 在 Apple Silicon 或 Linux 机器上做 CPU 级梯度一致性验证

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10: **Loop 1: Closed-Loop Verifiable-Reward RSI Training, DNA-Chained Specialist Crystallization & Bare-Silicon Serving
> L12: Omega Helix (`ollm` / `ollm-gb10`, with the local **`Omega Studio`** desktop app) is not a SaaS framework or a libr
> L16: > **Repo Scope & Language Disclosure:** `omega-helix` is the standalone pure-Omega LLM training, DNA specialist, an

## 星数曲线

```mermaid
xychart-beta
    title "drakestapleton/omega-helix 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `7037daa09d9e` · [字段定义](../../DATASET.md)*
