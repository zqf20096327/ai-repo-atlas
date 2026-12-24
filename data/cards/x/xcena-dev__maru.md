# xcena-dev/maru

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/xcena-dev/maru) · [官网](https://xcena-dev.github.io/maru/) · 组织维护

**面向 LLM 推理的 CXL/RDMA 共享内存 KV 缓存存储引擎**

Maru 是一个构建在共享内存池上的 LLM 推理 KV 缓存存储引擎：一个推理引擎计算 prompt 的 KV 并存入共享池，其他引擎直接加载而非重新计算前缀。支持三种池——CXL 交换机直连映射的共享 CXL 池、单 GPU 节点共享的本地 DRAM/CXL 池、无 CXL 的 GPU 节点经单向 RDMA 访问内存节点的 RDMA 池；MaruServer 仅管理元数据、不中继 KV 载荷。提供 vLLM 原生连接器（MaruKVConnector）及 LMCache/SGLang 存储后端集成，附带 marutop 监控与设备管理工具。要求 Ubuntu 24.04+、Python 3.12+，从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种共享池后端：CXL 直连映射、节点本地 DRAM/CXL、RDMA 远程内存池
- MaruKVConnector 原生接入 vLLM（需 v0.14+，异步加载需 v0.16+）
- 同时支持 LMCache 存储后端与 SGLang
- 插件机制（maru.handler_plugins 入口点）与 marutop 监控工具

## 适用场景

- 多个 vLLM 引擎间共享前缀 KV 缓存，避免重复计算
- GPU 节点无 CXL 时通过 RDMA 共享内存节点的缓存池
- 部署 LMCache 或 SGLang 时使用共享 CXL 存储后端
- 监控 DAX 池与各实例的 KV 缓存使用情况

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: **Maru** is a KV cache storage engine for LLM inference, built on shared memory pools. One engine computes the KV of
> L136: `MaruKVConnector` is a KV connector that plugs Maru into vLLM directly, without LMCache. vLLM loads it from the `m

## 星数曲线

```mermaid
xychart-beta
    title "xcena-dev/maru 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-06", "2026-12-24"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-25 67 → 2026-12-24 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1d316b1f6454` · [字段定义](../../DATASET.md)*
