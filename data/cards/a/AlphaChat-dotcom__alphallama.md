# AlphaChat-dotcom/alphallama

⭐ 36 · C++ · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/AlphaChat-dotcom/alphallama) · [官网](https://alphachat.com) · 个人维护

**在消费级 GPU 上本地运行超显存大小的 MoE 大模型推理服务**

llama.cpp 的一个 fork，面向消费级 GPU：通过专家卸载机制把 VRAM、锁定内存与磁盘上的模型文件当作统一的专家存储，热专家驻留 GPU、其余流式读入或由 CPU 并行计算，从而以交互速度运行数倍于显存容量的 GGUF 格式 MoE 模型。附带 OpenAI 兼容 HTTP 服务器 alphallama-serve（自动选择配置、可选多用户批处理）、本地语料 BM25 检索、多 token 预测解码，以及独立的 CUDA 引擎 AlphaInfer。提供 Linux/Windows/macOS 预编译包，也可从源码构建；继承 llama.cpp 的文件格式、工具与 C API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家卸载：VRAM+内存+磁盘联合存储，MoE 模型可超显存运行
- alphallama-serve 提供 OpenAI 兼容 API 并按机器自动选配置
- 内置 BM25 关键词索引与可选稠密重排序的本地语料检索
- AlphaInfer 独立 CUDA 引擎，可单独使用或作为服务后端

## 适用场景

- 在 16-32GB 显存的消费级显卡上本地运行大号 MoE 模型
- 搭建 OpenAI 兼容的本地推理 API 服务
- 对本地大文档库做关键词/向量检索式问答

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **Run large Mixture-of-Experts models on the GPU you already have.** AlphaLlama serves models several times larger
> L32: AlphaLlama is a fork of llama.cpp.
> L40: - **`alphallama-serve`**, an OpenAI-compatible HTTP server that picks a configuration for the model and GPU

## 星数曲线

```mermaid
xychart-beta
    title "AlphaChat-dotcom/alphallama 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 38
    line [3, 4, 10, 11, 13, 14, 16, 18, 20, 21, 23, 24, 31, 32, 34, 35, 34, 35, 35]
```

2026-11-08 3 → 2026-12-08 35（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b46e71160af4` · [字段定义](../../DATASET.md)*
