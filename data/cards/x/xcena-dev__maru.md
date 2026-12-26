# xcena-dev/maru

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/xcena-dev/maru) · [官网](https://xcena-dev.github.io/maru/) · 组织维护

**为 LLM 推理提供 CXL/RDMA 共享内存 KV 缓存存储引擎**

Maru 是面向 LLM 推理的 KV cache 存储引擎：一个引擎计算 prompt 的 KV 并存入共享内存池，其他引擎加载该 KV 而非重算前缀。支持三种池：经 CXL 交换机直接映射的 CXL 内存池、单 GPU 节点内共享的本地 DRAM/CXL 池、无 CXL 的 GPU 节点经单向 RDMA 访问的内存节点池；MaruServer 仅管理元数据、不中继 KV 数据。通过原生 vLLM 连接器（MaruKVConnector，要求 vLLM v0.14+）接入 vLLM，并以 cxl 后端支持 LMCache 与 SGLang；附 marutop 监控工具与软失败插件机制。运行要求 Ubuntu 24.04+、Python 3.12+，CXL 路径需 DAX 设备，remote 存储需 RDMA NIC。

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

- CXL / RDMA / 本地节点三种共享内存池，KV 前缀跨引擎复用免重算
- 原生 vLLM 连接器 MaruKVConnector，LMCache 与 SGLang 经 cxl 后端集成
- marutop 监控与 DAX 设备管理工具随包安装
- 软失败插件机制：插件缺失或损坏不影响 KV cache 运行

## 适用场景

- 多个 vLLM 引擎间共享 KV cache，避免重复计算相同 prompt 前缀
- 无 CXL 硬件的 GPU 节点经 RDMA 使用内存节点的 DRAM/CXL 池
- SGLang 或 LMCache 场景下接入共享 CXL 内存做 P2P KV 共享与 disaggregated prefill

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: **Maru** is a KV cache storage engine for LLM inference, built on shared memory pools. One engine computes the KV of
> L21: - **vLLM, LMCache and SGLang** — The native vLLM connector (`MaruKVConnector`) supports every backend. LMCache and 
> L134: `MaruKVConnector` is a KV connector that plugs Maru into vLLM directly, without LMCache. vLLM loads it from the `m

## 星数曲线

```mermaid
xychart-beta
    title "xcena-dev/maru 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-06", "2026-12-26"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-27 67 → 2026-12-26 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `69918fd825f0` · [字段定义](../../DATASET.md)*
