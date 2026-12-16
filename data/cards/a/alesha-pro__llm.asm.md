# alesha-pro/llm.asm

⭐ 8,418 · Assembly · MIT · 推送 2026-12-15 · [GitHub](https://github.com/alesha-pro/llm.asm) · 个人维护

**裸机 UEFI Ring-0 AI 操作系统：在 RTX 3090 上本地运行 Qwen 模型**

用纯 x86-64 NASM 与手写 Ampere SM86 SASS 实现的 UEFI Ring-0 操作系统与 GPU 推理引擎，绕过 Linux、CUDA 与 NVIDIA 驱动，直接从 UEFI 启动并在单张 RTX 3090 上运行 Qwen4-35B-A3B（64K 上下文占用约 22 GB VRAM）。内置 Tiny C 编译器与 RAM-FS，模型可编写、编译并热重载 Ring-0 应用；提供分栏 UI、OpenAI 风格 HTTP/SSE API（:8080）。仓库另含七个模块：Linux CPU 引擎、SMP 裸机 OS、Mini-GPT 训练器、hypervisor、eBPF 守护等。构建需 nasm、binutils 等工具链；硬件限定 RTX 30xx/Ampere，RAM 需达镜像大小的 1.5 倍。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UEFI 直接启动，无 Linux/CUDA/驱动/libc，单卡 RTX 3090 运行 35B MoE 模型
- 手写 26,641 条 SM86 SASS 指令槽，覆盖 DP4A GEMV、Tensor Core prefill 与 MoE 内核
- 内置 Tiny C 编译器与 RAM-FS，模型在 Ring-0 内编写并热重载应用
- 纯 NASM TCP/IP 栈在 :8080 提供 OpenAI 风格 HTTP/SSE API 与 Web UI

## 适用场景

- 在单张 Ampere GPU 上脱离操作系统直接运行本地大模型
- 让模型在 Ring-0 沙箱中生成并热重载 C/Web 应用
- 研究从冷启动到 GPU 初始化到 token 生成的完整裸机推理路径

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A self-evolving Ring-0 AI operating system and GPU inference engine written in pure x86-64 NASM and hand-assembled
> L22: Modern AI stacks pull in gigabytes of Linux, Python, PyTorch, CUDA runtime, and kernel drivers before generating a 
> L119: ./bin/llm-asm serve /path/to/model.gguf -- --port 8080

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/llm.asm 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 9243
    line [159, 1455, 2147, 2855, 3649, 4275, 4703, 5446, 5821, 6072, 6358, 6594, 6893, 7015, 7072, 7209, 7626, 8418]
```

2026-11-26 159 → 2026-12-16 8,418（+8,259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d7abd5616839` · [字段定义](../../DATASET.md)*
