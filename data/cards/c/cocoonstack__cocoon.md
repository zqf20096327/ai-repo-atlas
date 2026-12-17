# cocoonstack/cocoon

⭐ 276 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/cocoonstack/cocoon) · [官网](https://cocoonstack.github.io/cocoon/) · 组织维护

**基于 Cloud Hypervisor 的轻量 MicroVM 引擎，类 Docker CLI 管理 VM**

基于 Cloud Hypervisor（默认）与 Firecracker 双后端的轻量级 MicroVM 引擎，以 Go 编写，采用每 VM 一个 hypervisor 进程、守护进程可选的架构。提供 Docker 风格的 CLI（create/run/exec/clone 等），支持 OCI 镜像与云端镜像导入、运行中 VM 快照与基于 reflink 的克隆、跨节点热迁移、CNI 网络（TC redirect 数据路径）、内存气球、Windows 11 客户机（UEFI + Hyper-V enlightenments）以及 sqlite/json 可切换元数据引擎。Linux amd64/arm64 提供二进制发布，源码经 make 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OCI VM 镜像拉取（内核+rootfs 分层，EROFS blob 缓存）与云端镜像 qcow2 自动转换
- 运行中 VM 快照/克隆，克隆默认内存写时复制并持有共享源租约
- CNI 网络：multi-queue virtio-net TAP 经 TC redirect 接线，多 NIC 与热调整
- Firecracker 后端（--fc）约 125ms 启动、每 VM 开销 <5 MiB（仅限 OCI 镜像）

## 适用场景

- 为 AI 工作负载提供隔离的 MicroVM 沙箱环境
- 搭建云桌面或短生命周期的开发环境
- 跨节点迁移运行中的 VM 并做快照批量克隆
- 在 Linux 上用类 Docker CLI 管理多台轻量虚拟机

## 场景标签

 · 领域:云计算/虚拟化基础设施

## 证据(README 行号)

> L3: Lightweight MicroVM engine with dual hypervisor backends: Cloud Hypervisor (default) and Firecracker.
> L10: - **Docker-like CLI** — `create`, `run`, `start`, `stop`, `list`, `inspect`, `console`, `exec`, `rm`, `clone`, `sta

## 星数曲线

```mermaid
xychart-beta
    title "cocoonstack/cocoon 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 265 --> 277
    line [266, 268, 269, 271, 272, 273, 274, 275, 276, 276]
```

2026-11-18 266 → 2026-12-17 276（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `acbbac60efb3` · [字段定义](../../DATASET.md)*
