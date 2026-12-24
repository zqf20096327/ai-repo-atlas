# Azure/dacs

⭐ 46 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Azure/dacs) · 组织维护

**为 Kubernetes 数据密集型工作负载提供分布式对象存储缓存的系统**

DACS 是面向 Kubernetes 上数据密集型工作负载的分布式缓存系统，在应用与远程对象存储之间部署高吞吐缓存层，利用节点本地存储减少重复远程读取并提高数据访问吞吐。应用通过 CacheClient、DACS Python 客户端或 StorageIntercept 访问数据；Kubernetes 缓存控制器基于 Cache 自定义资源创建并协调缓存工作负载。当前处于 pre-release 阶段，API 与部署行为可能变动，且假定单一信任域，不支持多租户隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在应用与远程对象存储之间提供高吞吐缓存层
- Kubernetes 缓存控制器基于 Cache 自定义资源协调缓存工作负载
- 提供 CacheClient、Python 客户端与 StorageIntercept 三种接入方式
- 发布 OCI charts 与容器镜像，可匿名拉取

## 适用场景

- 在 AKS 集群上加速数据密集型工作负载对远程对象存储的读取
- 为生产环境部署、扩缩容与运维缓存服务
- 通过 Python 客户端在应用中接入缓存

## 场景标签

 · 领域:云基础设施/存储缓存

## 证据(README 行号)

> L5: Distributed Accelerator for Cloud Storage (DACS) is a distributed caching
> L11: DACS is intended for Kubernetes users who operate data-heavy workloads and for
> L58: The Kubernetes cache controller creates and reconciles cache workloads from a

## 星数曲线

```mermaid
xychart-beta
    title "Azure/dacs 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-19", "2026-12-24"]
    y-axis "stars" 17 --> 48
    line [19, 20, 21, 22, 38, 43, 45, 46, 46]
```

2026-11-25 19 → 2026-12-24 46（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ed66304482ff` · [字段定义](../../DATASET.md)*
