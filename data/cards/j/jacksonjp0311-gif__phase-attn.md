# jacksonjp0311-gif/phase-attn

⭐ 32 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jacksonjp0311-gif/phase-attn) · [官网](https://jacksonjp0311-gif.github.io/phase-attn/) · 个人维护

**降低 LLM 长上下文 KV 显存占用的 llama.cpp 补丁与量化工具集**

PhaseAttn 是一套围绕 KV 缓存压缩的项目：提供 phase_q2/phase_e8 量化、双相 FP16 工作记忆 frontier、MMSE 温度均衡、.phasepkt swarm 序列化格式，以及针对 llama.cpp 的 Vulkan 补丁（v4–v7），宣称在 24 GB 消费级 GPU 上运行 256K–1M 上下文。附带 PhaseLoRA-E8 适配器训练脚本、Hugging Face 上发布的 GGUF 模型、WebGPU 演示页面与 4 页技术论文，并用 SHA-256 receipt 记录各版本结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 llama.cpp 的 Vulkan KV 压缩补丁（v7 为 33 文件、3,630 行）
- 发布 PhaseGemma4-31B 与 PhaseQwen4-35B-A3B GGUF 模型至 Hugging Face
- .phasepkt 格式支持跨 Agent 的 KV 状态传输与免重 prefill 恢复
- 提供 WebGPU 在线演示与 4 页技术论文 PDF

## 适用场景

- 在消费级 GPU 上运行超长上下文的 Qwen/Gemma 类模型
- 在多个 Agent 之间传递已预填充的对话状态
- 研究 KV 缓存量化与注意力压缩方法

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: PhaseAttn v4.0: PhaseLoRA 1-Bit E8 + Hippocampal Swarm .phasepkt + Native llama.cpp Vulkan
> L13: **Universal Biphasic Working-Memory Frontier + MMSE Key Temperature Equalization, Gemma 4 Algebraic `K=V` Fusion (`
> L32: - **Native `llama.cpp` Vulkan Patch (`v7` + `v6` + `v5` + `v4`):** llamacpp/README.md (v7 33-file patch)

## 星数曲线

```mermaid
xychart-beta
    title "jacksonjp0311-gif/phase-attn 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 33
    line [13, 32]
```

2026-12-31 13 → 2027-01-01 32（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `8c68cf546ac1` · [字段定义](../../DATASET.md)*
