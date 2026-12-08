# NVIDIA/nv-embedding-cache

⭐ 33 · C++ · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/NVIDIA/nv-embedding-cache) · 组织维护

**推荐系统的高性能分层 embedding 查找缓存 SDK**

面向推荐系统的领域专用 SDK，处理超出单卡 GPU 显存容量的 embedding 查找。机制上组合 GPU/主机内存的多级软件缓存与定制 CUDA 内核，提供四种内存分配配置：全量 GPU 线性内存、GPU 缓存加线性内存、含远程参数服务器的分层缓存、纯 CPU 主机内存查找。提供 Python 绑定与 C++ 接口（如 NVEmbedding/HierarchicalEmbeddingLayer），附带样例、基准测试脚本与文档。构建需 CUDA 12.8+、CMake、C++17 编译器，Redis 仅部分测试可选。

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

- 四种分层内存配置（GPULayer/LinearUVM/Hierarchical/HostLayer）
- GPU/主机内存多级缓存与定制 CUDA 内核加速 embedding 查找
- 提供 Python 绑定与 C++ 接口及样例、基准测试脚本

## 适用场景

- 推荐系统推理时 embedding 超出 GPU 显存容量的场景
- 需要 GPU 缓存加主机内存或远程参数服务器分层存放 embedding
- 纯 CPU 环境下通过多线程查找 embedding

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L7: NV Embedding Cache is a domain-specific SDK for high performance recommender systems embedding lookup.
> L9: The main focus is recommender inference with embeddings that exceed the local GPU's memory capacity.
> L24: - CUDA 12.8+ (earlier version will work with minor code changes)

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/nv-embedding-cache 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-21", "2026-12-08"]
    y-axis "stars" 28 --> 34
    line [29, 31, 32, 33, 33]
```

2026-11-07 29 → 2026-12-08 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `32d728099090` · [字段定义](../../DATASET.md)*
