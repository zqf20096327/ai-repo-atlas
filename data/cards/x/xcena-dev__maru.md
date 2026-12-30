# xcena-dev/maru

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/xcena-dev/maru) · [官网](https://xcena-dev.github.io/maru/) · 组织维护

**面向 LLM 推理的 CXL/RDMA 共享内存 KV 缓存存储引擎**

Maru 是面向 LLM 推理的 KV 缓存存储引擎：一个推理引擎计算 prompt 的 KV 后存入共享内存池，其他引擎直接加载而无需重算前缀。支持三类池：经 CXL 交换机直连映射的 CXL 内存池、单 GPU 节点内共享的本地 DRAM/CXL/NVMe 池、无 CXL 的 GPU 节点经单向 RDMA 访问的内存节点池；MaruServer 仅管理元数据不中继 KV 负载。通过原生 vLLM 连接器、LMCache 存储后端与 SGLang 后端接入，附带 marutop 监控工具。要求 Ubuntu 24.04+、Python 3.12+，Apache 2.0 许可。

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

- 多引擎共享 KV 池，复用已存 KV 避免重算前缀
- 三种池类型：CXL 直连、节点本地 DRAM/CXL/NVMe、RDMA 内存节点
- 原生 vLLM 连接器 MaruKVConnector，支持所有后端
- 插件机制经 maru.handler_plugins 入口点注册，软失败加载

## 适用场景

- 多个 vLLM 引擎间共享 prompt 前缀的 KV 缓存
- 无 CXL 硬件的 GPU 节点通过 RDMA 使用内存节点池
- LMCache 场景下的 P2P KV 共享与分离式 prefill

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: **Maru** is a KV cache storage engine for LLM inference, built on shared memory pools. One engine computes the KV of
> L21: - **vLLM, LMCache and SGLang** — The native vLLM connector (`MaruKVConnector`) supports every backend. LMCache and 
> L136: `MaruKVConnector` is a KV connector that plugs Maru into vLLM directly, without LMCache. vLLM loads it from the `m

## 星数曲线

```mermaid
xychart-beta
    title "xcena-dev/maru 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-30"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-12-01 67 → 2026-12-30 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a99eb57c4447` · [字段定义](../../DATASET.md)*
