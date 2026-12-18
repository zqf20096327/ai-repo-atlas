# kgpp34/KumaBox

⭐ 76 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kgpp34/KumaBox) · 个人维护 · 中文 README

**给 AI agent 提供微虚拟机沙箱运行的运行时**

KumaBox 是一个基于 KVM 与 Cloud Hypervisor 的 Linux microVM 运行时，将 agent 工作负载隔离在微虚拟机中执行。单机管理镜像、沙箱生命周期、客户机操作、网络（TAP/eBPF）、存储与快照，通过 CLI 和 HTTP API 使用；架构上由常驻守护进程管理元数据（SQLite）与 VMM 进程，Rust guest init 监督处理 vsock 命令的 Go agent。运行需 Linux、/dev/kvm 与 root 权限，可用 Go 1.24.4+ 从源码构建，提供 systemd 单元与 SDK 目录，并支持 E2B 兼容 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 快照保存/恢复/克隆与休眠，支持增量内存捕获（mmap restore + Delta capture）
- 镜像管理：从 registry 拉取，导入 Docker archive 与 OCI layout
- TAP/eBPF 网络、cgroup v2 资源隔离、VFIO PCI 直通与 virtio-fs 共享
- CLI + HTTP API 双入口，daemon 经 Unix socket 接收命令

## 适用场景

- 为 agent 自动化任务提供隔离的执行沙箱
- 在单机上运行不受信任的工作负载并控制 CPU/内存配额
- 用快照克隆快速批量创建同构沙箱环境

## 场景标签

 · 领域:基础设施/沙箱运行时

## 证据(README 行号)

> L3:  A Linux microVM runtime for AI agents.
> L9: KumaBox runs agent workloads in KVM-isolated microVMs backed by Cloud Hypervisor.
> L166: External HTTP APIs, E2B compatibility, and reverse proxying are owned by

## 星数曲线

```mermaid
xychart-beta
    title "kgpp34/KumaBox 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 63 --> 77
    line [64, 65, 66, 68, 67, 68, 69, 70, 72, 75, 76]
```

2026-11-19 64 → 2026-12-18 76（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0e1b5ef71a67` · [字段定义](../../DATASET.md)*
