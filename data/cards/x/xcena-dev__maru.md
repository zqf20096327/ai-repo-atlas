# xcena-dev/maru

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/xcena-dev/maru) · [官网](https://xcena-dev.github.io/maru/) · 组织维护

**LLM 推理的 KV 缓存存储引擎，基于 CXL/RDMA 共享内存池**

Maru 是面向 LLM 推理的 KV 缓存存储引擎：一个引擎计算 prompt 的 KV 并存入共享内存池，其他引擎直接加载而不重算前缀。支持三种池——经 CXL 交换机直接映射的 CXL 池、单 GPU 节点内共享的本地 DRAM/CXL 池、经单向 RDMA 访问内存节点的 RDMA 池。提供 vLLM 原生连接器（MaruKVConnector），也可作为 LMCache 与 SGLang 的存储后端；核心保持厂商中立，厂商行为通过插件包注册。附带 marutop 监控与 DAX 设备管理工具。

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

- 共享 KV 池避免跨引擎重复计算前缀
- 三种池后端：CXL 直接映射、节点本地 DRAM/CXL、RDMA 内存节点
- MaruKVConnector 原生接入 vLLM（v0.14+），LMCache/SGLang 走 cxl 后端
- 插件机制（maru.handler_plugins 入口点）实现厂商中立扩展

## 适用场景

- 多个 vLLM 引擎共享同一前缀的 KV 缓存以减少重复计算
- 无 CXL 的 GPU 节点通过 RDMA 读写内存节点上的 KV 池
- 监控与运维 DAX 内存池及各实例用量

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: **Maru** is a KV cache storage engine for LLM inference, built on shared memory pools. One engine computes the KV of
> L126: `MaruKVConnector` is a KV connector that plugs Maru into vLLM directly, without LMCache. vLLM loads it from the `m
> L19: - **Local and remote pools** — Workers map a node-owned DRAM or CXL store, or a shared CXL pool, directly. GPU node

## 星数曲线

```mermaid
xychart-beta
    title "xcena-dev/maru 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-02", "2026-12-06", "2026-12-20"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-21 67 → 2026-12-20 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0bdeea03d7fb` · [字段定义](../../DATASET.md)*
