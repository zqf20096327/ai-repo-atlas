# kgpp34/KumaBox

⭐ 79 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/kgpp34/KumaBox) · 个人维护 · 中文 README

**面向 AI agent 的 Linux microVM 沙箱运行时**

基于 Cloud Hypervisor 与 KVM 的单机 microVM 运行时，通过 CLI 与 HTTP API 管理镜像、沙箱生命周期、来宾命令执行、网络、存储与快照；提供守护进程架构、warm pool、批量克隆与增量内存快照等机制。目标用户为需要隔离运行 agent 或不受信任工作负载的开发者。限制：需 Linux、/dev/kvm 与 root 权限；README 附带 2026 年基准测试数据及测试环境说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 KVM 隔离 microVM 中运行 agent 工作负载，后端为 Cloud Hypervisor
- CLI + HTTP API 管理镜像/沙箱/快照/网络/存储
- 快照克隆与 mmap restore，支持批量克隆（单批 1–64）
- TAP/eBPF 网络、cgroup v2 资源限制、VFIO PCI 直通

## 适用场景

- 为 AI agent 提供隔离的命令执行沙箱
- 在单机上运行不受信任的工作负载
- 需要快照克隆批量创建 worker 的自动化场景

## 场景标签

 · 领域:基础设施/沙箱运行时

## 证据(README 行号)

> L3:  A Linux microVM runtime for AI agents.
> L9: KumaBox runs agent workloads in KVM-isolated microVMs backed by Cloud Hypervisor.
> L11: snapshots on a single host, through a CLI and HTTP API.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `cf1e1020cc72` · [字段定义](../../DATASET.md)*
