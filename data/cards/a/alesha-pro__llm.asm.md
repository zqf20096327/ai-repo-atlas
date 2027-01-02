# alesha-pro/llm.asm

⭐ 10,023 · Assembly · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/alesha-pro/llm.asm) · 个人维护

**绕过 Linux/CUDA 的裸机 UEFI Ring-0 AI 操作系统，直接运行 MoE 大模型**

用纯 x86-64 NASM 与手写 Ampere SASS 实现的 UEFI Ring-0 可执行系统：从 UEFI 直接引导并自行初始化 RTX 3090 GPU（PCIe BAR0、GSP-RM 固件、GMMU），在无 Linux、无 CUDA、无 NVIDIA 驱动、无 libc 的环境下本地运行 Qwen4-35B-A3B，提供分屏聊天 UI、内置 Tiny C 编译器与 RAM-FS 供模型热更新应用，并通过自研 TCP/IP 栈在 :8080 暴露 OpenAI 兼容 API。限制：需 RTX 30xx/Ampere GPU 与 30+ GB 系统内存（加载器需将 GGUF 整块读入 RAM），主要面向 RTX 3090 验证；另提供 Linux 静态 ELF 与 RDNA4 引擎路径。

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

- UEFI Ring-0 直接引导，无 Linux/CUDA/NVIDIA 驱动/libc 依赖
- 26,641 条手写 SM86 SASS 指令槽实现 GEMV/Tensor Core/MoE 内核
- 内置 Tiny C 编译器与 RAM-FS，模型可编译并原子热更新 Ring-0 应用
- 纯 NASM TCP/IPv4 栈提供 OpenAI 兼容 HTTP/SSE API 与 Web UI

## 适用场景

- 在没有操作系统的裸机上直接运行本地大模型推理
- 研究 GPU 冷启动初始化与裸机 SASS 内核实现
- 让模型在运行时自我修改并热加载原生应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A self-evolving Ring-0 AI operating system and GPU inference engine written in pure x86-64 NASM and hand-assembled
> L6: Boots straight onto an RTX 3090 from UEFI with **zero Linux, zero CUDA, zero NVIDIA driver, and zero `libc`** — runn
> L56: Modern AI stacks pull in gigabytes of Linux, Python, PyTorch, CUDA runtime, and kernel drivers before generating a 

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/llm.asm 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4991 --> 10459
    line [5446, 5821, 6072, 6358, 6594, 6893, 7015, 7072, 7209, 7626, 8418, 8618, 8833, 8910, 8988, 9189, 9332, 9395, 9437, 9487, 9531, 9613, 9719, 9886, 9956, 10004, 10004]
```

2026-12-04 5,446 → 2027-01-02 10,004（+4,558）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3b8869d25ccd` · [字段定义](../../DATASET.md)*
