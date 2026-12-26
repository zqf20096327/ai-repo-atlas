# alesha-pro/llm.asm

⭐ 9,531 · Assembly · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/alesha-pro/llm.asm) · 个人维护

**绕过 Linux/CUDA 的裸金属 UEFI Ring-0 AI 操作系统与 GPU 推理引擎**

以纯 x86-64 NASM 与手写 Ampere SM86 SASS 实现的 UEFI Ring-0 可执行系统：从冷启动直接初始化 RTX 3090 GPU，本地运行 Qwen4-35B-A3B（64K 上下文占 22 GB VRAM），同时提供内置 Tiny C 编译器与 RAM-FS，模型可编写、编译并热重载 Ring-0 应用；附带纯 NASM TCP 栈提供 OpenAI 兼容 HTTP/SSE API 与 Web UI。硬件限制明确：需单张 RTX 3090（24 GB）与约 30–48 GB 系统内存；另支持 RDNA4 与 Linux 静态 ELF 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UEFI 裸金属启动，零 Linux/CUDA/NVIDIA 驱动/libc 运行 35B MoE 模型
- 内置 Tiny C 编译器与 RAM-FS，模型生成代码可原子热重载运行
- 26,641 条手写 SM86 SASS 指令槽实现 GEMV/Tensor Core/MoE 内核
- 纯 NASM TCP/IPv4 栈提供 ：8080 OpenAI HTTP/SSE API 与 Web UI

## 适用场景

- 在单张 RTX 3090 上脱离操作系统栈本地运行 35B 模型
- 让模型在 Ring-0 中实时编写和热重载小型 C/HTML 应用
- 研究 GPU 从 UEFI 冷启动到推理的底层初始化流程

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A self-evolving Ring-0 AI operating system and GPU inference engine written in pure x86-64 NASM and hand-assembled
> L26: Modern AI stacks pull in gigabytes of Linux, Python, PyTorch, CUDA runtime, and kernel drivers before generating a 
> L31: - **`64K` Context in `22 GB` VRAM:** Streams **`Qwen4-35B-A3B`** (`UD-IQ4_XS` + `11 GiB` PLE N-gram table via `EFI_

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/llm.asm 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 648 --> 10338
    line [1455, 2147, 2855, 3649, 4275, 4703, 5446, 5821, 6072, 6358, 6594, 6893, 7015, 7072, 7209, 7626, 8418, 8618, 8833, 8910, 8988, 9189, 9332, 9395, 9437, 9487, 9531]
```

2026-11-27 1,455 → 2026-12-26 9,531（+8,076）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7393a154e718` · [字段定义](../../DATASET.md)*
