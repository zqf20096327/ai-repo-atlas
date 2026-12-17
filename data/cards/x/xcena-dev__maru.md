# xcena-dev/maru

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/xcena-dev/maru) · [官网](https://xcena-dev.github.io/maru/) · 组织维护

**基于 CXL 共享内存的 LLM 推理 KV cache 存储引擎**

Maru 将可复用的 KV cache 存入共享内存（DRAM、本地 CXL 或远程内存池）供 LLM 推理引擎复用。提供 node 与 cxl 两类后端，通过 RDMA READ/WRITE 直接传输 KV payload，内存节点以共享 LRU 管理远端页面。提供原生 vLLM connector（MaruKVConnector）与 LMCache 存储后端两种接入方式，附带 marutop 监控与设备管理工具、插件机制（MARU_PLUGINS 软加载）。需 Ubuntu 24.04+、Python 3.12+，CXL 场景需 DAX 设备或仿真环境，远程存储需 RDMA NIC。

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

- 原生 vLLM connector（MaruKVConnector）与 LMCache 存储后端集成
- KV payload 经 RDMA READ/WRITE 直传，绕过元数据服务
- cxl 后端零拷贝直接映射共享 CXL 内存，GPU/内存节点间共享
- marutop 一体化监控：DAX 池、实例用量、延迟/吞吐面板

## 适用场景

- 单 GPU 节点上两个 vLLM 引擎间共享 KV cache
- 部署 CXL 内存池做推理 KV cache 的分离式存储
- P2P KV cache 共享与 disaggregated prefill 场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: **Maru** stores reusable KV cache in shared memory for LLM inference. The native vLLM connector supports the node ba
> L124: ## vLLM Integration
> L126: `MaruKVConnector` is a KV connector that plugs Maru into vLLM directly, without LMCache. vLLM loads it from the `m

## 星数曲线

```mermaid
xychart-beta
    title "xcena-dev/maru 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-02", "2026-12-06", "2026-12-17"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-18 67 → 2026-12-17 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `563ca55d88dd` · [字段定义](../../DATASET.md)*
