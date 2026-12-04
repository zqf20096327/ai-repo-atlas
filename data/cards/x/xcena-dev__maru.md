# xcena-dev/maru

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/xcena-dev/maru) · [官网](https://xcena-dev.github.io/maru/) · 组织维护

**面向 LLM 推理的 CXL/RDMA 共享内存 KV 缓存存储引擎**

Maru 是构建在 CXL 或 RDMA 共享内存池上的 KV cache 存储引擎，供多个 LLM 推理实例共享已计算的 KV 而非重复计算。提供 `cxl`（CXL 节点直接映射）与 `remote_cxl`（无 CXL 的 GPU 节点经单边 RDMA 访问内存节点 CXL）两种后端；由 Resource Manager、Metadata Server 与嵌入推理实例的 MaruHandler 客户端库组成。可作为 LMCache 存储后端或以 MaruKVConnector 直接接入 vLLM，支持插件机制与 marutop 监控工具。需 Ubuntu 24.04+、Python 3.12+、CXL DAX 设备或仿真环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `cxl` 与 `remote_cxl` 双后端：CXL 直接映射或经单边 RDMA（NIXL/UCX）访问内存节点
- 以 `maru_path` 配置作为 LMCache 原生存储后端，支持 P2P KV 共享与 disaggregated prefill
- MaruKVConnector 可不经 LMCache 直接接入 vLLM（v0.14+）
- vendor-neutral 插件入口与 marutop 监控/设备管理命令行工具

## 适用场景

- 多推理实例共享 KV cache 以复用已计算前缀
- 无 CXL 的 GPU 节点经 RDMA 使用内存节点的 CXL 内存池
- LMCache 的 disaggregated prefill 场景接入共享存储

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: **Maru** is a high-performance **KV cache storage engine built on shared memory pools**, designed for LLM inference 
> L166: `MaruKVConnector` is a KV connector that plugs Maru into vLLM directly, without LMCache. vLLM loads it from the `m
> L71: |**MaruHandler**|Client library embedded in LLM instances|`maru` Python package|

## 星数曲线

```mermaid
xychart-beta
    title "xcena-dev/maru 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-12-02", "2026-12-04"]
    y-axis "stars" 64 --> 69
    line [67, 65, 67, 68, 68]
```

2026-11-01 67 → 2026-12-04 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d340cfcb5963` · [字段定义](../../DATASET.md)*
