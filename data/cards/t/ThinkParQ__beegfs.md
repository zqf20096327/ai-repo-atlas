# ThinkParQ/beegfs

⭐ 250 · C++ · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/ThinkParQ/beegfs) · [官网](https://www.beegfs.io) · 组织维护

**面向 HPC 集群的并行文件系统，解决 I/O 密集型负载存储**

BeeGFS（前身为 FhGFS）是一个并行集群文件系统，由 ThinkParQ 开发，面向 I/O 密集型工作负载。该仓库包含 C/C++ 组件：元数据服务、存储服务、客户端内核模块和文件系统检查器；管理服务在 beegfs-rust 仓库，命令行工具在 beegfs-go 仓库。提供 x86 与 ARM 的预编译包，也可从源码构建（CMake 构建，支持 RPM/DEB 打包）。安装与管理指南见官方文档站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行集群文件系统，含元数据/存储服务与客户端内核模块
- x86 和 ARM 均提供多 Linux 发行版预编译包
- CMake 构建系统，支持 RPM/DEB 包生成与并行构建
- 跨仓库组件：Rust 管理服务、Go 命令行工具、protobuf/gRPC 接口定义

## 适用场景

- 为 HPC 集群搭建并行文件系统
- 处理 I/O 密集型工作负载的存储需求
- 为 AI/机器学习训练提供高性能存储后端

## 场景标签

 · 领域:HPC/分布式存储

## 证据(README 行号)

> L1: # BeeGFS Parallel File System
> L2: BeeGFS (formerly FhGFS) is the leading parallel cluster file system, developed with a strong focus
> L24: * `beegfs` - The main public repository containing all original C/C++ components, notably the

## 星数曲线

```mermaid
xychart-beta
    title "ThinkParQ/beegfs 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 241 --> 251
    line [242, 243, 244, 245, 246, 247, 249, 250, 250]
```

2026-12-02 242 → 2026-12-31 250（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8aa512c53c7f` · [字段定义](../../DATASET.md)*
