# alesha-pro/llm.asm

⭐ 3,649 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/alesha-pro/llm.asm) · 个人维护

**纯 x86-64 汇编实现的 LLM 推理/训练与裸机 OS 项目集**

包含五个子项目的汇编工程：纯 NASM 实现的 Qwen3-0.6B 静态 ELF 推理（15.1 KB）、可启动裸机 OS（25.4 KB）、带 Braille TUI 的从零 Mini-GPT 训练器（33.9 KB）、Ring -1 SVM hypervisor 与 Linux eBPF LSM。构建仅需 nasm 与 GNU binutils，运行需支持 AVX2+FMA+F16C 的 x86-64 CPU；Python 仅用于离线权重导出与参考校验。面向对系统底层与汇编实现感兴趣的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 x86-64 NASM 实现的 Qwen3-0.6B 推理，静态 ELF 15.1 KB，无 libc 无依赖
- 可启动裸机 OS，支持 BIOS+UEFI ISO 与 KVM 运行
- 从零实现的 Mini-GPT 训练器，带 80x24 Braille TUI，权重导出用 Python 脚本
- 附 llama.cpp/PyTorch 数值一致性校验与基准数据

## 适用场景

- 在不依赖 libc 的环境下运行本地 LLM 推理
- 在裸机或虚拟机上直接启动运行模型的 OS
- 学习 x86-64 汇编实现的 transformer 推理与训练
- 在 Linux 内核 eBPF LSM 场景运行小型 RNN

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L12: |`01`|`01-qwen3-inference/` · `Qwen3-0.6B` static ELF|**15.1 KB** (`15,064 B`)|Pure x86-64 NASM|`126.8 tok/s` (40T)
> L68: - **Requirements:** x86-64 CPU with **AVX2 + FMA + F16C**, `nasm`, and GNU `binutils` (`ld`, `objcopy`). Phase 2 IS

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/llm.asm 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 0 --> 3998
    line [159, 1455, 2147, 2855, 3649, 3649]
```

2026-11-26 159 → 2026-12-01 3,649（+3,490）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `27ac81ecfcab` · [字段定义](../../DATASET.md)*
