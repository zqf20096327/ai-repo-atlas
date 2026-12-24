# AlphaChat-dotcom/alphallama

⭐ 43 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/AlphaChat-dotcom/alphallama) · [官网](https://alphachat.com) · 组织维护

**消费级 GPU 上运行超出显存容量的 MoE 大模型的本地推理服务**

llama.cpp 的 fork，保留 GGUF 格式、工具与 C API，新增 MoE 专家卸载：热专家驻留 GPU，其余从内存/磁盘流式读取或由 CPU 并行计算，使数倍于 VRAM 的模型可交互速度解码。提供 OpenAI 兼容的 HTTP 服务器 alphallama-serve，自动测量机器并选择配置；附带多 token 预测解码、BM25 本地语料检索、可选 AlphaInfer CUDA 引擎。提供各平台预编译包，也可用 CMake 自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家卸载：VRAM、锁定内存与磁盘文件合并为统一的 expert store
- OpenAI 兼容服务器 alphallama-serve，自动按 GPU 选配置
- 保留 llama.cpp 的 GGUF、工具链与公开 API，并跟踪上游
- 可选 AlphaInfer 第二 CUDA 引擎（Qwen3.5/3.6/3.8 系列）

## 适用场景

- 在消费级 RTX 显卡上运行超出显存的 MoE GGUF 模型
- 本地起一个 OpenAI 兼容 API 给现有应用接入
- 对本地大文档语料做 BM25/稠密检索与上下文组装

## 场景标签

`推理引擎` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: **Run large Mixture-of-Experts models on the GPU you already have.** AlphaLlama serves models several times larger
> L65: AlphaLlama is a fork of llama.cpp.
> L74: - **`alphallama-serve`**, an OpenAI-compatible HTTP server that picks a configuration for the model and GPU

## 星数曲线

```mermaid
xychart-beta
    title "AlphaChat-dotcom/alphallama 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19 --> 44
    line [21, 23, 24, 31, 32, 34, 35, 34, 35, 36, 38, 39, 40, 41, 42, 42]
```

2026-11-25 21 → 2026-12-24 42（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `167ad09aa986` · [字段定义](../../DATASET.md)*
