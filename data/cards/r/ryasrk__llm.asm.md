# ryasrk/llm.asm

⭐ 12 · Assembly · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ryasrk/llm.asm) · 个人维护

**给底层/嵌入式开发者用汇编实现的大模型推理引擎**

以 x86-64 NASM 编写的 LLM 推理与训练项目集：含 Qwen3 静态 ELF 推理器、可启动裸机 OS、Mini-GPT 训练器、SVM hypervisor 内核补丁器与 eBPF LSM 五个子项目，零 libc、零运行时依赖，二进制仅数十 KB。本 fork 在上游基础上新增手写 PTX CUDA 后端（经 driver API JIT）与 OpenAI 兼容服务器（/v1/chat/completions、流式、工具调用）。构建需 nasm 与 GNU binutils，CPU 需 AVX2+FMA+F16C，GPU 后端需 compute capability 8.0+ 的 NVIDIA 卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 x86-64 汇编实现，零 libc、零运行时依赖，二进制 15–75 KB
- 手写 PTX 内核走 CUDA driver API，无 CUDA toolkit，支持 2-bit 三值模型 int8 路径
- OpenAI 兼容服务器：流式、工具调用、JSON mode、KV 快照恢复
- 支持 Qwen3-0.6B 推理、Mini-GPT 训练、裸机 OS 与 eBPF LSM 等五种形态

## 适用场景

- 在无 libc、无运行时依赖的极简环境里跑本地 LLM 推理
- 研究汇编级 GPU kernel 与 CUDA driver API 编程
- 在 hypervisor Ring -1 或 Linux eBPF 中嵌入模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: > inference engine (`01`) and an **OpenAI-compatible server**. Bugs in the GPU parts belong
> L17: Hand-written PTX kernels, driven from NASM through the CUDA **driver** API (`libcuda.so.1`). There is no
> L32: - **Server** (`scripts/server.py`): `/v1/chat/completions` and `/v1/responses`, streaming, tool calls,

## 星数曲线

```mermaid
xychart-beta
    title "ryasrk/llm.asm 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 13
    line [3, 6, 7, 8, 9, 11, 12, 12]
```

2026-12-03 3 → 2027-01-01 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `9175e8c5cd59` · [字段定义](../../DATASET.md)*
