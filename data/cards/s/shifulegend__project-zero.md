# shifulegend/project-zero

⭐ 64 · C · MIT · 推送 2026-12-27 · [GitHub](https://github.com/shifulegend/project-zero) · [官网](https://github.com/shifulegend/project-zero/discussions) · 个人维护

**纯 C 编写的 CPU 端 LLM 推理引擎，无 GPU 无依赖**

用 C99 从零实现的 CPU 推理引擎，产出单一二进制 pz，无 Python、无第三方库。支持三元权重模型（BitNet b1.58、Falcon3-1.58bit、Ternary-Bonsai）、MoE 模型（DeepSeek-V2、Qwen3-MoE）及普通 GGUF 模型，内置模型目录（按 RAM 推荐、SHA-256 校验）与下载器，提供 OpenAI 兼容 API 与内置网页聊天。限制：GGUF 需 x86 AVX2，Qwen3-MoE 已加载但未测试，Qwen3-8B Q4_K_M 速度慢于 llama.cpp 并作为开放问题列出。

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

- 单二进制分发，零第三方依赖，安装脚本校验 release checksum
- 启动时自动选择 SIMD 路径（AVX-512 VNNI/AVX2/ARM NEON 等）并带首运行校准
- 支持 LoRA、视觉输入、投机解码、KV 缓存量化与跨机分层（--remote-layers）
- 自检探针：量化输出层困惑度超容差自动回退 BF16

## 适用场景

- 在没有 GPU 的 CPU 服务器上运行 GGUF 与 BitNet 三元模型
- 通过 OpenAI 兼容 API 向本地应用提供推理服务
- 在低配 x86 设备上按 RAM 选择并下载合适模型文件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: An LLM inference engine for CPUs, written from scratch in C. One binary (`pz`), no GPU, no Python,
> L8: mixture-of-experts models (DeepSeek-V2, Qwen3-MoE) and ordinary GGUF models, and serves them over an
> L111: - Web chat and an OpenAI-compatible `/v1/chat/completions`, `/v1/completions`

## 星数曲线

```mermaid
xychart-beta
    title "shifulegend/project-zero 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-30", "2027-01-01"]
    y-axis "stars" 57 --> 65
    line [58, 59, 61, 62, 63, 64, 64]
```

2026-12-03 58 → 2027-01-01 64（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0fa90562e6ba` · [字段定义](../../DATASET.md)*
