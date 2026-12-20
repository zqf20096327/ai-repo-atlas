# modelscope/dash-infer

⭐ 271 · C · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/modelscope/dash-infer) · [官网](https://dashinfer.readthedocs.io/) · 组织维护 · 中文 README

**多硬件架构 LLM 推理引擎，覆盖 CUDA/x86/ARMv9**

C++ 运行时实现的 LLM 推理引擎，为开发者提供模型服务能力。支持 Continuous Batching、自研 SpanAttention 分页注意力、Prefix Cache（GPU/CPU 交换）、InstantQuant 免微调量化与 GPTQ 加载，提供 C++ 与 Python 接口及异步请求接口，可配合 fastChat 提供 OpenAI 兼容 API 服务，并附带支持 Qwen-VL 等多模态模型的 VLM 工具包。依赖极少，几乎全部静态链接。运行需要相应硬件：CUDA 11.4-12.4 GPU、支持 AVX2 的 x86 CPU 或支持 SVE 的 ARMv9 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 CUDA、x86（AVX2/AMX）、ARMv9（SVE）多种硬件架构
- Continuous Batching、SpanAttention 分页注意力与 Prefix Cache
- InstantQuant 免微调 int8/int4 量化，支持加载 GPTQ 模型
- 提供 C++/Python 接口，可经 fastChat 提供 OpenAI 兼容 API

## 适用场景

- 在 GPU 或国产 ARM CPU（如倚天710）上部署 Qwen/LLaMA/ChatGLM 等开源模型
- 搭建 OpenAI 兼容的推理 API 服务
- 免微调量化以降低部署成本
- 为 Qwen-VL 等多模态模型提供推理服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L14: Written in C++ runtime, DashInfer aims to deliver production-level implementations highly optimized for various har
> L17: DashInfer is a highly optimized LLM inference engine with the following core features:
> L48: - **CUDA GPUs**: Support CUDA Version from 11.4 - 12.4, and supports various CUDA compute architectures like SM70 -

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/dash-infer 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-19", "2026-12-20"]
    y-axis "stars" 270 --> 273
    line [272, 271, 271]
```

2026-12-09 272 → 2026-12-20 271（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `364533a935da` · [字段定义](../../DATASET.md)*
