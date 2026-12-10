# alesha-pro/llm.asm

⭐ 6,893 · Assembly · MIT · 推送 2026-12-08 · [GitHub](https://github.com/alesha-pro/llm.asm) · 个人维护

**裸机 UEFI Ring-0 AI 操作系统，单卡运行 MoE 模型**

以纯 x86-64 NASM 与手写 Ampere SASS 编写的 UEFI Ring-0 可执行系统：从 UEFI 直接引导 RTX 3090，不依赖 Linux、CUDA、NVIDIA 驱动与 libc，在显存内运行 35B MoE 模型（64K 上下文）。内置 Tiny C 编译器与 RAM-FS，模型可调用 agent 工具编写、编译并热重载 Ring-0 C 应用；提供分屏 UI、OpenAI 兼容 HTTP/SSE API（:8080）与 nvtop 风格 GPU HUD。构建需 nasm、binutils、dosfstools、mtools、python3；运行需 Ampere GPU 与 e1000 系网卡方可提供网络 API。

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

- UEFI 裸机引导，运行时不依赖 Linux/CUDA/驱动/libc
- 模型可生成并热重载 Ring-0 C 应用（内置 Tiny C 编译器与 RAM-FS）
- OpenAI 格式 HTTP/SSE API 与可编辑 Web UI（纯 NASM TCP/IPv4 实现）
- 仓库含 7 个低层 AI 子系统：GPU 引擎、CPU 引擎、裸机 OS、Mini-GPT 训练器、hypervisor、eBPF 守卫等

## 适用场景

- 在单张 RTX 3090 上离线运行 Qwen 系列模型并对话
- 让模型在运行时生成、编译并热重载原生 C 或 Web 应用
- 研究 UEFI 裸机 GPU 初始化与手写 SASS 推理内核

## 场景标签

`推理引擎` `聊天机器人` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **A self-evolving Ring-0 AI operating system and GPU inference engine written in pure x86-64 NASM and hand-assembled
> L33: - **Live Themes, Reasoning & Ring-0 `:8080` API:** `set_theme` repaints `1280x800` in `<2 ms`; `/effort off|low|hig
> L109: Write the resulting ISO to a USB drive or attach it as a UEFI CD-ROM (`q35`, `OVMF`, VFIO GPU passthrough, RAM >= 

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/llm.asm 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 0 --> 7566
    line [159, 1455, 2147, 2855, 3649, 4275, 4703, 5446, 5821, 6072, 6358, 6594, 6893]
```

2026-11-26 159 → 2026-12-10 6,893（+6,734）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7db06601d8ef` · [字段定义](../../DATASET.md)*
