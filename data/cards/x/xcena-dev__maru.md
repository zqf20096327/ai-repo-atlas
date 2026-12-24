# xcena-dev/maru

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/xcena-dev/maru) · [官网](https://xcena-dev.github.io/maru/) · 组织维护

**面向 LLM 推理的 CXL/RDMA 共享内存 KV 缓存存储引擎**

Maru 是构建在共享内存池之上的 KV cache 存储引擎：一个引擎计算 prompt 的 KV 并存入共享池，其他引擎直接加载以避免重算前缀。支持三种池：通过 CXL 交换机直接映射的 CXL 内存池、单 GPU 节点内共享的本地池、以及无 CXL 的 GPU 节点经单向 RDMA 访问的内存节点池；MaruServer 仅维护元数据、不转发 KV 载荷。通过原生连接器接入 vLLM（要求 v0.14+），也可作为 LMCache 与 SGLang 的存储后端。需 Ubuntu 24.04+、Python 3.12+、gcc 13.3+/cmake 3.28.3+，从源码安装。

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

- 共享 KV 缓存：引擎复用公共池中的 KV 而非重算前缀
- 三种后端：CXL 直接映射、节点本地 DRAM/CXL、RDMA 内存节点池
- MaruKVConnector 原生接入 vLLM，无需 LMCache
- marutop 命令行监控工具：池用量、实例占用、时延/吞吐面板

## 适用场景

- 多个 vLLM 引擎间共享前缀 KV 缓存以减少重算
- 无 CXL 网卡场景下通过 RDMA 共享内存节点的 KV 池
- CXL 附加节点直接映射共享 CXL 内存部署 LMCache/SGLang
- 监控与运维 DAX 设备与 KV 池容量

## 场景标签

 · 领域:LLM 推理基础设施/存储

## 证据(README 行号)

> L8: **Maru** is a KV cache storage engine for LLM inference, built on shared memory pools. One engine computes the KV of
> L134: `MaruKVConnector` is a KV connector that plugs Maru into vLLM directly, without LMCache. vLLM loads it from the `m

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5145265a0cd0` · [字段定义](../../DATASET.md)*
