# NVIDIA/TensorRT-LLM

⭐ 15,192 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/NVIDIA/TensorRT-LLM) · [官网](https://nvidia.github.io/TensorRT-LLM) · 组织维护

**面向开发者的 LLM/视觉生成推理优化库，在 NVIDIA GPU 上高效运行**

开源的推理优化库，为 LLM 与视觉生成（Visual Gen）模型提供专用内核（attention、GEMM、MoE 等）与运行时算法优化（Prefill-Decode 分离、Wide EP、投机解码等），通过 Python API 定义模型并构建 Python/C++ 推理运行时。面向需要在 NVIDIA GPU 上部署与服务的开发者，支持 Blackwell 等架构，并支持扩散模型视觉生成与 Day-0 模型接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 48,421 位贡献者
- 涨星:近 1 天 **+12**(自 20261016 起算)

## 能力要点

- Python API 定义 LLM，并提供 Python 与 C++ 推理运行时组件
- 专用内核覆盖 attention/GEMM/MoE 等常见推理操作
- 运行时优化含 Prefill-Decode 分离、专家并行、投机解码、KV Cache 压缩
- 支持视觉生成扩散模型与 GPT-OSS/EXAONE 等模型 Day-0 支持

## 适用场景

- 在 NVIDIA GPU 集群上部署高吞吐 LLM 服务
- 对 DeepSeek、Llama 等开源模型做推理加速
- 部署视觉生成（扩散模型）推理服务
- 在 Jetson AGX Orin 等边缘设备上部署 LLM

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  TensorRT LLM optimizes inference for LLMs and Visual Gen models with specialized kernels for common operations, an 
> L129: * [03/22] TensorRT LLM is now fully open-source, with developments moved to GitHub!
> L280: TensorRT LLM is an open-sourced library for optimizing LLM and Visual Gen inference. It provides state-of-the-art 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/TensorRT-LLM 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 14912 --> 15217
    line [14978, 14983, 14986, 14937, 15038, 15064, 15072, 15073, 15075, 15079, 15084, 15087, 15101, 15105, 15108, 15113, 15117, 15122, 15134, 15139, 15146, 15151, 15157, 15163, 15179, 15192]
```

2026-10-31 14,978 → 2026-12-04 15,192（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bdc89a4fa2b3` · [字段定义](../../DATASET.md)*
