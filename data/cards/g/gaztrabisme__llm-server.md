# gaztrabisme/llm-server

⭐ 10 · Python · MIT · 推送 2026-10-18 · [GitHub](https://github.com/gaztrabisme/llm-server) · 个人维护

**单张 RTX 5080 上运行 MoE 大模型推理的本地服务器配置**

基于 llama.cpp 的本地推理服务器工程，针对单 GPU 消费级工作站上的 MoE 模型部分专家卸载做配置：在 RTX 5080 16GB 上运行 Qwen3.5-35B-A3B，UD-Q4_K_XL 量化下约 50 tok/s。附带 FastAPI 智能代理（采样预设、冷启动自动拉起容器、空闲关停）、OpenAI/Anthropic 兼容 API、llm-bench 基准框架与 12 组优化实验记录。要求 NVIDIA CUDA GPU、Docker 与 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MoE 部分专家卸载：单张 16GB GPU 运行 35B 总参模型
- FastAPI 代理提供采样预设、冷启动与空闲关停
- OpenAI 兼容 API 及 Anthropic Messages 端点
- llm-bench 基准框架与量化质量对比数据

## 适用场景

- 在消费级单卡工作站上本地部署大模型推理服务
- 为应用提供 OpenAI 兼容的本地 API 端点
- 复现单卡 MoE 推理的量化与卸载参数调优

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Local LLM inference server using llama.cpp, optimized for MoE model offloading on a single-GPU consumer workstation.
> L9: Includes a smart proxy with sampling presets and cold start, a benchmarking framework (`llm-bench`), Docker builds f
> L94: The server exposes an OpenAI-compatible API:

## 星数曲线

```mermaid
xychart-beta
    title "gaztrabisme/llm-server 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5ffbdc0c201b` · [字段定义](../../DATASET.md)*
