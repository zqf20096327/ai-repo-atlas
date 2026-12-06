# kgpp34/KumaBox

⭐ 66 · Go · MIT · 推送 2026-12-01 · [GitHub](https://github.com/kgpp34/KumaBox) · 个人维护 · 中文 README

**面向 agent 与不可信负载的 microVM 沙箱运行时**

KumaBox 是一个 Linux microVM 运行时，用 KVM 隔离的 microVM（基于 Cloud Hypervisor）承载 agent 工作负载与不可信任务，通过 CLI 与 HTTP API 在单机上管理镜像、沙箱生命周期、来宾操作、网络（TAP/eBPF）、存储与快照。架构上由常驻 daemon 经 Unix socket 接收 CLI 操作并监管 VMM 进程，元数据存于 SQLite；每个沙箱有独立内核与可写 ext4 磁盘。运行需 Linux、KVM 与 root 权限，可下载 Releases 或以 Go 1.24.4+ 源码构建，提供 Python/TypeScript SDK 与实验性 E2B 适配器。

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

- KVM 隔离 microVM 沙箱，基于 Cloud Hypervisor，CLI 与认证 HTTP API 两种入口
- 支持镜像导入（Docker archive/OCI）、快照保存/恢复/克隆/休眠与主机间迁移
- TAP/eBPF 网络、cgroup v2 资源限制、virtio-fs 共享与 VFIO PCI 直通
- 提供 Python/TypeScript SDK 及实验性 E2B 协议适配器

## 适用场景

- 为 AI agent 提供隔离执行环境运行不可信代码
- 用快照克隆批量启动短生命周期沙箱
- 单机上管理 microVM 的网络、存储与端口转发

## 场景标签

 · 领域:基础设施/沙箱运行时

## 证据(README 行号)

> L3:  A Linux microVM runtime for AI agents.
> L9: KumaBox runs agent workloads in KVM-isolated microVMs backed by Cloud Hypervisor.
> L11: snapshots on a single host, through a CLI and HTTP API.

## 星数曲线

```mermaid
xychart-beta
    title "kgpp34/KumaBox 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-25", "2026-12-03", "2026-12-06"]
    y-axis "stars" 58 --> 67
    line [59, 64, 65, 66, 65, 64, 65, 66, 66]
```

2026-11-06 59 → 2026-12-06 66（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `859ab4a4bf35` · [字段定义](../../DATASET.md)*
