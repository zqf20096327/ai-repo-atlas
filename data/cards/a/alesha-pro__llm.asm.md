# alesha-pro/llm.asm

⭐ 8,618 · Assembly · MIT · 推送 2026-12-16 · [GitHub](https://github.com/alesha-pro/llm.asm) · 个人维护

**零 Linux/CUDA 的裸金属 UEFI AI 操作系统与 GPU 推理引擎**

以纯 x86-64 NASM 和手写 Ampere SM86 SASS 实现的 Ring-0 操作系统与推理引擎：UEFI 直接启动到 RTX 3090，不经 Linux、CUDA 或 NVIDIA 驱动，本地运行 Qwen 35B MoE 模型（64K 上下文、22 GB 显存）。内置 Tiny C 编译器与 RAM-FS，模型可在分屏 UI 中生成、编译并热重载 Ring-0 C 应用；纯 NASM TCP 栈在 :8080 提供 OpenAI 兼容 HTTP/SSE API 与 Web UI。另含 Linux 静态 ELF 引擎、CPU 裸金属 OS、Mini-GPT 训练器等模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单张 RTX 3090 裸金属运行 Qwen 35B MoE，64K FP16 KV 上下文占 22 GB 显存
- 26,641 个手写 SM86 SASS 指令槽，覆盖 DP4A GEMV、Tensor Core prefill 与 MoE 内核
- 内置 Tiny C 编译器与 RAM-FS：模型调用 app_write/app_run 生成并热重载 Ring-0 应用
- 纯 NASM TCP/IPv4 栈提供 OpenAI 兼容 HTTP/SSE API 与可编辑 Web UI（:8080）

## 适用场景

- 在无操作系统的裸机上直接运行大模型推理
- 通过 :8080 的 OpenAI 兼容 API 从局域网访问本地模型
- 让模型在运行时自我修改并构建原生 Ring-0 C/Web 应用
- 学习 GPU 从冷启动到 SASS 内核的底层实现细节

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A self-evolving Ring-0 AI operating system and GPU inference engine written in pure x86-64 NASM and hand-assembled
> L22: Modern AI stacks pull in gigabytes of Linux, Python, PyTorch, CUDA runtime, and kernel drivers before generating a 
> L33: - **Live Themes, Reasoning & Ring-0 `:8080` API:** `set_theme` repaints `1280x800` in `<2 ms`; `/effort off|low|hig

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/llm.asm 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 9463
    line [159, 1455, 2147, 2855, 3649, 4275, 4703, 5446, 5821, 6072, 6358, 6594, 6893, 7015, 7072, 7209, 7626, 8418, 8618]
```

2026-11-26 159 → 2026-12-17 8,618（+8,459）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9995ea45b5fb` · [字段定义](../../DATASET.md)*
