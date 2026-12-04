# alesha-pro/llm.asm

⭐ 5,446 · Assembly · MIT · 推送 2026-12-03 · [GitHub](https://github.com/alesha-pro/llm.asm) · 个人维护

**用纯 x86-64 汇编实现的 Qwen3 推理、裸机 OS 与 Mini-GPT 训练器**

由 6 个子项目组成的汇编工程：Phase 1 提供 Qwen3-0.6B 静态 ELF 推理，Phase 2 提供可从 USB 引导的裸机 OS，Phase 3 提供带 Braille TUI 的 Mini-GPT 训练器，另有 SVM hypervisor、eBPF LSM、Zero-App OS 三个扩展阶段。全部以 x86-64 NASM 编写，不依赖 libc，通过 make 构建，附 PyTorch 对齐验证与多线程基准数据。面向系统编程与推理引擎研究者；要求 CPU 支持 AVX2+FMA+F16C（可降级构建）。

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

- Qwen3-0.6B 推理静态 ELF，15.1 KB，零 libc 依赖
- 可引导裸机 OS，支持 USB 启动与 QEMU/Proxmox 运行
- 从零实现的 Mini-GPT 训练器，带 80x24 Braille TUI
- 提供与 PyTorch 的逐 token 对齐验证结果

## 适用场景

- 在无操作系统的裸机环境直接运行 LLM 推理
- 从零实现并训练一个小型 GPT 模型
- 研究 x86-64 汇编级推理内核与 SIMD 优化

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L12: |`01`|`01-qwen3-inference/` · `Qwen3-0.6B` static ELF|**15.1 KB** (`15,064 B`)|Pure x86-64 NASM|`126.8 tok/s` (40T)
> L61: - **01 · Qwen3 Inference (`15.1 KB`):** `python3 scripts/export_weights.py --model-dir models/qwen3-0.6b-bf16 --out

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/llm.asm 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 5974
    line [159, 1455, 2147, 2855, 3649, 4275, 4703, 5446]
```

2026-11-26 159 → 2026-12-04 5,446（+5,287）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d8fa45691917` · [字段定义](../../DATASET.md)*
