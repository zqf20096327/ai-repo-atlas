# zhihu/ZhiLight

⭐ 906 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/zhihu/ZhiLight) · 组织维护 · 中文 README

**面向开发者的 Llama 系模型 GPU 推理加速引擎**

知乎与面壁智能开发的 LLM 推理引擎，通过自研张量与显存管理、融合内核、双流 all-reduce 重叠、INT8/FP8/AWQ/GPTQ 量化内核等方式加速 Llama 及其变体模型的推理，官方说明针对 PCIe 接口 GPU 场景。支持 TP/PP、动态批处理、prefix cache、MoE 与 DeepSeek MLA，提供改编自 vllm 的 OpenAI 兼容异步接口。需编译 wheel 或使用 Docker 镜像运行，依赖 CUDA 运行时、cuBLAS、NCCL，亦支持通过 ROCm 在 AMD GPU 构建。README 自称较主流开源引擎有性能优势（其基准测试含部分场景中不占优的结果）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Llama/DeepSeek/Qwen2/Mixtral 等模型与 MoE、DeepSeek MLA
- 原生 INT8/SmoothQuant/FP8/AWQ/GPTQ 量化与 Marlin GPTQ 内核
- 异步 OpenAI 兼容接口，支持 TP/PP、动态批、prefix cache、chunked prefill
- 提供 CUDA 与 AMD ROCm/HIP 两种构建路径及官方 Docker 镜像

## 适用场景

- 在 PCIe GPU 环境部署 Llama/DeepSeek/Qwen 系列模型推理服务
- 通过 OpenAI 兼容接口为下游应用提供模型服务
- 在 AMD ROCm 平台构建运行 LLM 推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: ✨ __ZhiLight__ ✨is a highly optimized LLM inference engine developed by Zhihu and ModelBest Inc. The "Zhi" in its na
> L15: * Asynchronous OpenAI compatible interface adapted from vllm
> L48: ZhiLight only depends on the CUDA runtime, cuBLAS, NCCL, and a few Python packages in requirements.txt. You can use

## 星数曲线

```mermaid
xychart-beta
    title "zhihu/ZhiLight 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2027-01-01", "2027-01-02"]
    y-axis "stars" 904 --> 907
    line [906, 905, 906, 906]
```

2026-12-04 906 → 2027-01-02 906（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d9d49572d002` · [字段定义](../../DATASET.md)*
