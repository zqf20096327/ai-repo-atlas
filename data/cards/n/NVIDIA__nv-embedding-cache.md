# NVIDIA/nv-embedding-cache

⭐ 34 · C++ · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/NVIDIA/nv-embedding-cache) · 组织维护

**面向推荐系统的分层嵌入查表加速 SDK**

NVIDIA 出品的领域专用 SDK，用于推荐系统推理中的嵌入查表加速：通过 GPU/主机内存软件缓存与定制 CUDA 内核组合，处理超出单卡显存容量的嵌入表。提供四种层级配置（全 GPU、GPU 缓存+线性内存、含远程参数服务器的分层缓存、纯 CPU 查表），提供 Python 绑定与 C++ 层（GPUEmbeddingLayer 等类），附文档、示例与基准测试脚本。需 CUDA 12.8+、C++17 编译器、CMake、Python 3.10+ 与 Torch，Redis 仅为部分测试所需的可选依赖；推荐经 Docker 环境构建。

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

- 四种内存层级配置（GPULayer/LinearUVM/Hierarchical/HostLayer）
- Python 绑定与 C++ 层双接口
- 含 docs/overview、samples、benchmarks 文档与基准脚本
- 提供 Dockerfile 满足全部构建前置条件

## 适用场景

- 推荐模型推理时嵌入表超出单卡显存容量
- 需要在 GPU/主机内存间做分层嵌入缓存
- 对嵌入查表做基准测试与配置选型

## 场景标签

`推荐系统` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L7: NV Embedding Cache is a domain-specific SDK for high performance recommender systems embedding lookup.
> L8: We accelerate embedding lookups with a combination of SW caches in GPU/Host memory and customized CUDA kernels.
> L9: The main focus is recommender inference with embeddings that exceed the local GPU's memory capacity.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/nv-embedding-cache 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-18", "2026-12-19"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-20 32 → 2026-12-19 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `fd7c4b112d7c` · [字段定义](../../DATASET.md)*
