# Azure/dacs

⭐ 45 · C++ · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Azure/dacs) · 组织维护

**面向 Kubernetes 数据密集型负载的分布式缓存加速系统**

DACS 在 Kubernetes 上的应用与远程对象存储之间部署高吞吐缓存层，缓存服务器使用节点本地存储减少重复远程读取，提升数据访问吞吐。访问路径包括 CacheClient、Python 客户端与 StorageIntercept；Kubernetes 缓存控制器基于 Cache 自定义资源创建并协调缓存工作负载，调度器将缓存 Pod 放置到合适节点。当前为 pre-release 软件，API 与部署行为可能变动；安全模型假设单一信任域，不支持多租户隔离。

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

- 应用与远程对象存储之间的分布式高吞吐缓存层
- 基于 Kubernetes Cache 自定义资源的控制器与调度器
- 提供 CacheClient、Python 客户端与 StorageIntercept 三种访问路径
- OCI charts 与镜像可匿名拉取

## 适用场景

- 在 AKS 集群上为数据密集型负载加速对象存储读取
- 用本地 NVMe 存储构建缓存数据面
- 为缓存数据面或客户端组件做二次开发与测试

## 场景标签

 · 领域:云基础设施/存储

## 证据(README 行号)

> L5: Distributed Accelerator for Cloud Storage (DACS) is a distributed caching
> L6: system for data-intensive workloads on Kubernetes. It places a high-throughput
> L11: DACS is intended for Kubernetes users who operate data-heavy workloads and for
> L40: Use the **deployment user guide** to prepare local NVMe/RAID

## 星数曲线

```mermaid
xychart-beta
    title "Azure/dacs 星数(近 10 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-15", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 15 --> 47
    line [17, 18, 19, 20, 21, 22, 38, 43, 45, 45]
```

2026-11-11 17 → 2026-12-10 45（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ac08c2b5e260` · [字段定义](../../DATASET.md)*
