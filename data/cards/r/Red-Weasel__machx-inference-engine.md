# Red-Weasel/machx-inference-engine

⭐ 16 · C++ · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Red-Weasel/machx-inference-engine) · 个人维护

**面向 Intel Arc GPU 的本地 LLM C++/SYCL 推理引擎**

用 C++/SYCL 编写的本地大模型推理引擎，针对 Intel Arc GPU（开发基于两张 Arc Pro B70）提供 XMX/DPAS 内核、GGUF 量化权重（Q4_K–Q8_0 等）、多 GPU 流水线与张量并行，并内置 OpenAI 兼容服务（ie serve）。覆盖 Qwen3.8、DeepSeek-V4.1、MiMo-V2.6、GLM-5.3、Hy4-flash、Inkling 2 Mini 等文本与图像输入模型，另有 LTX-2.5 文生视频；附带 LoRA/微调脚本。配套 Dream 桌面工作区可启停引擎并混合调用本地与云端模型。限制方面，README 未在可见部分给出安装编译步骤细节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++/SYCL 内核利用 Intel Arc XMX（DPAS）指令
- 支持 Q4_K/Q5_K/Q6_K/Q8_0 等量化权重与多 GPU 拆分（--gpus N）
- OpenAI 兼容服务器 ie serve，支持图像输入与 tool-call 语法约束
- 附带 LoRA 训练脚本与 .jsonl 微调（经 Dream/引擎）

## 适用场景

- 在没有 CUDA 生态的 Intel Arc 显卡上本地运行大模型
- 用两张 Arc Pro B70 组多卡跑长上下文与并发请求
- 通过 OpenAI 兼容接口把本地模型接入现有客户端

## 场景标签

`推理引擎` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3: # Mach X — LLM Inference Engine for Intel Arc
> L5: **A C++/SYCL local LLM inference engine for Intel Arc GPUs, built and tuned on two Arc Pro B70 cards: XMX kernels, q

## 星数曲线

```mermaid
xychart-beta
    title "Red-Weasel/machx-inference-engine 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2027-01-02"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-04 14 → 2027-01-02 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e5d6acbc9ec0` · [字段定义](../../DATASET.md)*
