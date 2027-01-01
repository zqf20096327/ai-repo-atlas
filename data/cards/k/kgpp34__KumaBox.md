# kgpp34/KumaBox

⭐ 79 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/kgpp34/KumaBox) · 个人维护 · 中文 README

**面向 AI agent 的 KVM microVM 沙箱运行时**

KumaBox 在 Linux 主机上用 Cloud Hypervisor 提供的 KVM microVM 运行 agent 与不受信任工作负载，通过 CLI 与 HTTP API 管理镜像、沙箱生命周期、访客命令执行、文件传输、TAP/eBPF 网络、存储与快照。架构上由常驻 daemon 通过 Unix socket 接收 CLI 操作，管理 SQLite 元数据并监督 VMM 进程；每个沙箱有独立内核与可写 ext4 磁盘。提供快照克隆、暖池、批量克隆与增量内存捕获等机制。运行需要 Linux、/dev/kvm 与 root 权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 KVM 隔离的 microVM 中运行 agent 工作负载，基于 Cloud Hypervisor
- 支持快照保存/恢复/克隆/休眠与批量克隆（1–64 个）
- TAP/eBPF 网络、cgroup v2 资源隔离、virtio-fs 共享与 VFIO 直通
- 提供 CLI 与 HTTP API，含 E2B 兼容接口与参考 SDK

## 适用场景

- 为 AI agent 提供隔离的代码执行沙箱环境
- 在单机上批量克隆沙箱 worker 并行运行任务
- 运行不受信任的工作负载并限制其 CPU/内存/进程资源

## 场景标签

 · 领域:云计算基础设施/沙箱运行时

## 证据(README 行号)

> L3:  A Linux microVM runtime for AI agents.
> L9: KumaBox runs agent workloads in KVM-isolated microVMs backed by Cloud Hypervisor.

## 星数曲线

```mermaid
xychart-beta
    title "kgpp34/KumaBox 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 64 --> 80
    line [65, 66, 68, 67, 68, 69, 70, 72, 75, 76, 77, 78, 79, 79]
```

2026-12-02 65 → 2027-01-01 79（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ae399f37bbc4` · [字段定义](../../DATASET.md)*
