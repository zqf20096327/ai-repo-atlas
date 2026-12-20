# alesha-pro/llm.asm

⭐ 8,988 · Assembly · MIT · 推送 2026-12-19 · [GitHub](https://github.com/alesha-pro/llm.asm) · 个人维护

**裸机 UEFI Ring-0 AI 操作系统：单卡 RTX 3090 本地推理 Qwen MoE 模型**

以纯 x86-64 NASM 与手写 Ampere SASS 实现的 UEFI Ring-0 可执行系统：从 UEFI 直接启动、自 bring-up RTX 3090 GPU，无 Linux、CUDA 与 NVIDIA 驱动地运行 Qwen4-35B-A3B（64K 上下文占 22 GB 显存），并提供 Tiny C 编译器、RAM-FS、应用热重载、分屏 UI 与 :8080 上的 OpenAI 兼容 HTTP/SSE API。仓库另含静态 Linux 引擎、纯汇编 CPU 推理引擎与可启动 SMP CPU OS 等模块。面向底层系统与本地推理实验者；构建需 nasm/binutils 等工具链，运行需 24 GB 显存 Ampere GPU 与约 30 GB 系统内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UEFI Ring-0 直接启动，无 Linux/CUDA/libc 运行 Qwen4-35B-A3B
- 内置 Tiny C 编译器与 RAM-FS，模型可写编译并热重载 Ring-0 应用
- OpenAI 兼容 HTTP/SSE API 与 Web UI 经纯 NASM TCP 栈提供于 :8080
- 另有静态 Linux GPU 引擎、AMD RDNA4 引擎与纯汇编 CPU 引擎模块

## 适用场景

- 在单张 RTX 3090 上无操作系统依赖地本地运行 35B MoE 模型
- 研究 GPU bring-up 与手写 SASS 内核的实现方式
- 让模型在运行时生成并热更新 Ring-0 C/Web 应用
- 通过 LAN 上的 OpenAI 兼容 API 接入本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A self-evolving Ring-0 AI operating system and GPU inference engine written in pure x86-64 NASM and hand-assembled
> L26: Modern AI stacks pull in gigabytes of Linux, Python, PyTorch, CUDA runtime, and kernel drivers before generating a 
> L31: - **`64K` Context in `22 GB` VRAM:** Streams **`Qwen4-35B-A3B`** (`UD-IQ4_XS` + `11 GiB` PLE N-gram table via `EFI_

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/llm.asm 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 9870
    line [159, 1455, 2147, 2855, 3649, 4275, 4703, 5446, 5821, 6072, 6358, 6594, 6893, 7015, 7072, 7209, 7626, 8418, 8618, 8833, 8910, 8988]
```

2026-11-26 159 → 2026-12-20 8,988（+8,829）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6dce1d72b456` · [字段定义](../../DATASET.md)*
