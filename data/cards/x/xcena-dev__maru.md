# xcena-dev/maru

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/xcena-dev/maru) · [官网](https://xcena-dev.github.io/maru/) · 组织维护

**为 LLM 推理提供 CXL 共享内存上的 KV cache 存储引擎**

Maru 是一个 KV cache 存储引擎，将可复用的 KV cache 存放在共享内存（DRAM、本地 CXL 或远端内存池）中供 LLM 推理使用，提供 node 与直映射 cxl 两类后端，支持 vLLM 原生 connector、LMCache 与 SGLang。KV 数据绕过元数据服务，远端 worker 通过 RDMA READ/WRITE 直接访问；内存节点在 COMMIT 后发布 key，满载时 GPU 本地跳过新写入、内存节点使用共享 LRU。安装需 Ubuntu 24.04+、Python 3.12+、gcc/cmake 及 CXL DAX 设备，随包提供 marutop 监控与设备管理工具。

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

- 原生 vLLM connector（MaruKVConnector，需 vLLM v0.14+）
- LMCache 原生存储后端（maru_path/maru_pool_size 配置）
- KV 载荷绕过元数据服务，远端经 RDMA 直接读写
- marutop 提供 DAX 池/实例用量、延迟吞吐监控与设备管理

## 适用场景

- 单 GPU 节点上两个 vLLM 引擎间共享 KV cache
- 通过 CXL 共享内存做跨节点 KV cache 共享
- LMCache 场景下的 P2P KV 共享与分离式 prefill

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: **Maru** stores reusable KV cache in shared memory for LLM inference. The native vLLM connector supports the node ba
> L124: `MaruKVConnector` is a KV connector that plugs Maru into vLLM directly, without LMCache. vLLM loads it from the `m

## 星数曲线

```mermaid
xychart-beta
    title "xcena-dev/maru 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 64 --> 70
    line [65, 67, 68, 69, 69]
```

2026-11-07 65 → 2026-12-07 69（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `98c946e0d5b3` · [字段定义](../../DATASET.md)*
