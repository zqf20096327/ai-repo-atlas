# kgpp34/KumaBox

⭐ 76 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kgpp34/KumaBox) · 个人维护 · 中文 README

**给 AI agent 与不可信负载提供 KVM microVM 沙箱运行时**

KumaBox 在单台 Linux 主机上以 Cloud Hypervisor 驱动 KVM 隔离的 microVM 运行 agent 工作负载，通过 CLI 与 HTTP API 管理镜像、沙箱生命周期、客户机操作、网络、存储与快照。架构上由常驻守护进程经 Unix socket 接收指令并监管 VMM 进程，元数据存于 SQLite，每个沙箱有独立内核与可写磁盘。运行需 Linux、/dev/kvm 与 root 权限，提供 systemd 单元，可从 Releases 下载或以 Go 1.24.4+ 源码构建。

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

- 镜像支持从 registry 拉取及导入 Docker/OCI 归档
- 快照保存、恢复、克隆、休眠与跨主机迁移
- TAP/eBPF 网络、cgroup v2 资源限制、VFIO PCI 直通
- 提供 E2B 兼容的对外 HTTP API 与 SDK 客户端库

## 适用场景

- 为 AI agent 执行的代码提供 microVM 级隔离沙箱
- 在单机上批量创建、克隆和回收自动化任务沙箱
- 运行来源不可信的工作负载并隔离其文件与网络

## 场景标签

 · 领域:基础设施/沙箱运行时

## 证据(README 行号)

> L3:  A Linux microVM runtime for AI agents.
> L9: KumaBox runs agent workloads in KVM-isolated microVMs backed by Cloud Hypervisor.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7929e746639b` · [字段定义](../../DATASET.md)*
