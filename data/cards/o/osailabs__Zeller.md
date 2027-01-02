# osailabs/Zeller

⭐ 3 · Cuda · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/osailabs/Zeller) · [官网](https://huggingface.co/OSAILABS) · 组织维护

**面向开发者的 Zig 编写 transformer 训练与推理引擎**

OSAI Labs 用 Zig 实现的 transformer 训练与推理引擎，训练、分词、推理与 OpenAI 兼容 HTTP 服务全程无 Python。CUDA 后端覆盖 NVIDIA Hopper 与 Blackwell 架构，支持 BF16、FP8 与 FP4 精度，内置 HBM 静态内存规划器、逐步 CUDA Graph 捕获、原生 PTX WGMMA 内核与 NCCL 多卡集合通信；另提供纯 Zig BPE 分词器（读取 HuggingFace tokenizer.json）、OpenAI 格式 HTTP 服务器、JSON 架构 DSL 与可恢复 checkpoint。Tenstorrent Blackhole 后端已在其硬件上验证。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 Python：训练、分词、推理与 OpenAI HTTP 服务循环均为原生实现
- CUDA 后端覆盖 Hopper（sm_90a）与 Blackwell（sm_100a/sm_120a），支持 BF16/FP8/FP4
- 逐步 CUDA Graph 捕获与静态 HBM 单块内存规划器
- 纯 Zig BPE 分词器与 OpenAI 兼容 HTTP/1.1 服务器（--serve）

## 适用场景

- 在 NVIDIA H100/H200/B200/RTX 50 系上训练 transformer 模型
- 以 OpenAI 兼容 API 形式部署模型推理服务
- 绕开 Python ML 框架做训练内核与内存布局实验
- 在 Tenstorrent Blackhole 硬件上运行训练与推理

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Zeller is a transformer training & inference engine written in Zig by OSAI Labs. It plans GPU memory before the fir
> L12: The CUDA backend targets NVIDIA Hopper (`sm_90a`, H200/H100) and Blackwell (`sm_100a`/`sm_120a`, B200/RTX 50-series

## 星数曲线

```mermaid
xychart-beta
    title "osailabs/Zeller 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ba0c36ce75ad` · [字段定义](../../DATASET.md)*
