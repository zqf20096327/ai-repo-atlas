# hamb1y/nimblechonk

⭐ 122 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/hamb1y/nimblechonk) · 个人维护

**在单张16GB显卡上原生运行Mistral 5 Nano的推理引擎与OpenAI服务器**

NimbleChonk 是 Linux 下的 C++20/CUDA/AVX-512 推理引擎与 OpenAI 兼容服务器，目标硬件为单张 16 GB 消费级 GPU 加 30–32 GB 内存，运行原生 MXFP4 量化的 Mistral 5 Nano 95B-A7B 模型。机制上采用 radix 缓存与 NVMe 检查点避免 agent 会话重复 prefill，用 AVX-512 BF16 在 CPU 上零显存运行 Pixtral ViT 视觉部分，并提供 CXR2 自定义超低位宽 MoE 量化格式。附带 SvelteKit 控制台、JSON 遥测 API 与基准测试脚本。AMD ROCm 与 Windows 构建为实验状态，未经维护者实机验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容服务器 + 内置 SvelteKit 控制台（SSE 遥测、多模态聊天、缓存检查器）
- Radix 缓存与 NVMe 检查点，多轮 agent 会话免于重复 prefill
- AVX-512 BF16 零显存 CPU 视觉（Pixtral ViT）
- 512K 上下文（host KV 可至 1M），全部 14,336 个专家保持原生 MXFP4

## 适用场景

- 在工作站上本地服务 Mistral 5 Nano 并以 OpenAI API 接入编码 agent
- 多轮长上下文编码会话中复用前缀、缩短 prefill 时间
- 显存受限时把视觉编码器留在 CPU 运行，避免专家被逐出

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: **NimbleChonk** is a native **C++20 / CUDA / AVX-512 / AVX-VNNI / AVX2 / `io_uring`** inference engine and OpenAI-c
> L43: Run `nimblechonk serve` and open `http://127.0.0.1:4001/` for the built-in SvelteKit 5 console (live SSE telemetry,

## 星数曲线

```mermaid
xychart-beta
    title "hamb1y/nimblechonk 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 96
    line [4, 53, 88, 88]
```

2026-12-30 4 → 2027-01-02 88（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `10c14d12d2f7` · [字段定义](../../DATASET.md)*
