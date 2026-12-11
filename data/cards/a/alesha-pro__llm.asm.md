# alesha-pro/llm.asm

⭐ 6,893 · Assembly · MIT · 推送 2026-12-08 · [GitHub](https://github.com/alesha-pro/llm.asm) · 个人维护

**无 OS/CUDA 的裸金属 UEFI 汇编 LLM 推理引擎与自进化 Ring-0 AI OS**

以纯 x86-64 NASM 与手工 SASS 编写的 UEFI Ring-0 可执行系统：从零初始化 RTX 3090 GPU（PCIe、GSP-RM 固件、GMMU），不依赖 Linux、CUDA、NVIDIA 驱动或 libc，本地运行 Qwen 35B MoE 模型并生成文本。内置 Tiny C 编译器与 RAM-FS，模型可调用 app_write/app_run 等工具编写并热重载 Ring-0 C 应用；提供分栏 UI、:8080 OpenAI 兼容 HTTP/SSE API。构建需 nasm/binutils 等主机工具，镜像写入 USB 后 UEFI 启动。另含 7 个 CPU 推理、训练、eBPF 等子模块。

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

- 纯 NASM + 手工 SM86 SASS 实现 GPU 初始化与推理内核（26,641 条指令槽）
- 单卡 RTX 3090 上运行 35B MoE，64K 上下文占用 22 GB 显存
- 内置 Tiny C 编译器与 RAM-FS，支持模型驱动的原子热重载应用
- :8080 提供 OpenAI 兼容 HTTP/SSE API 与 Web UI

## 适用场景

- 在没有 Linux/CUDA 环境的单卡 Ampere GPU 机器上直接启动运行 LLM
- 研究和学习 Ampere SASS 内核与 UEFI 裸金属 GPU 编程
- 通过局域网 API/网页界面与本地模型交互并让模型生成 Ring-0 应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A self-evolving Ring-0 AI operating system and GPU inference engine written in pure x86-64 NASM and hand-assembled
> L22: Modern AI stacks pull in gigabytes of Linux, Python, PyTorch, CUDA runtime, and kernel drivers before generating a 
> L25: - **No Linux, No CUDA, No `nvidia.ko`, No `libc`:** Pure UEFI x86-64 Ring-0 bootloader (`loader.asm`) initializes p

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/llm.asm 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 7566
    line [159, 1455, 2147, 2855, 3649, 4275, 4703, 5446, 5821, 6072, 6358, 6594, 6893, 6893]
```

2026-11-26 159 → 2026-12-11 6,893（+6,734）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5cb85952d5bf` · [字段定义](../../DATASET.md)*
