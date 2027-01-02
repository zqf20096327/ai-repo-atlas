# yhfgyyf/magnon

⭐ 4 · Cuda · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/yhfgyyf/magnon) · 个人维护 · 中文 README

**无 Python 依赖的原生 C++/Rust LLM/VLM 推理引擎**

以 Rust + C++20/CUDA/PTX 实现的推理引擎，单可执行文件加 CUDA 共享库运行，不含 Python/PyTorch/transformers/Triton 运行时依赖。直接从磁盘流式读取 Hugging Face 与 ModelScope 的 .safetensors 权重，通过 OpenAI/Anthropic/SGLang 兼容的 HTTP/SSE API 提供文本、图像、工具调用与推理输出；调度器含连续批处理、DFly2.1/DFlash2 投机解码与 GPU+主机内存两级前缀缓存。仅支持 Linux x86_64，需源码编译，面向 NVIDIA Blackwell SM120 与 Ada SM89 GPU 及特定模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 Python/PyTorch/Triton 运行时依赖，单可执行文件运行
- 两级 GPU + 主机内存前缀缓存（Hy4.1-flash 70K 续问 TTFT 105 ms）
- DFly2.1/DFlash2 投机解码与连续批处理
- OpenAI/Anthropic/SGLang 兼容 HTTP/SSE API

## 适用场景

- 在 RTX PRO 6000/RTX 4090 上本地部署 Muse-Glimmer/Qwen4/Hy4.1-flash 模型
- 为应用提供 OpenAI 兼容的本地文本与视觉推理服务
- 长文档场景下复用前缀缓存降低续问延迟

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **Magnon** is a native **C++20 / CUDA / PTX + Rust** LLM & VLM inference engine for **Hy4.1-flash, Muse-Glimmer and
> L12: Magnon streams Hugging Face and ModelScope `.safetensors` weights directly from disk. It serves text, images, tool 
> L130: - **OS**: Linux x86_64

## 星数曲线

```mermaid
xychart-beta
    title "yhfgyyf/magnon 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e6d10fa1c97a` · [字段定义](../../DATASET.md)*
