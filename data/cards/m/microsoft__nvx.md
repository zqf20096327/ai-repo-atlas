# microsoft/nvx

⭐ 891 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/microsoft/nvx) · 组织维护

**面向 agent 工作负载的跨平台 micro-VM 沙箱**

NVX 是基于 OpenVMM 构建的 micro-VM 沙箱，以硬件强制隔离运行不可信工作负载，guest 为 Linux，由微软 MSR 系统研究组与 Azure Systems Research 基于 Nanvix 研究成果联合开发。仓库提供 Linux/KVM、Linux/MSHV、Windows/WHP 三种 hypervisor 后端的构建与运行命令，内置 Alpine、Ubuntu、Azure Linux 三种 userland；预构建包可免 Rust 运行，也可经 cargo 从源码构建，并提供 nvx crate 库供程序直接启动 microVM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 OpenVMM，以硬件强制隔离运行不可信工作负载
- 支持 KVM、MSHV、Windows Hypervisor Platform 三种后端
- 支持 Alpine、Ubuntu、Azure Linux 三种 guest userland
- 提供 nvx crate 库，可在自有程序中启动 microVM

## 适用场景

- 以隔离 micro-VM 运行不可信的 agentic 工作负载
- 在同一内核上引导 Alpine/Ubuntu/Azure Linux 用户态做实验
- 通过 nvx 库在自有程序中集成 microVM 启动与恢复

## 场景标签

 · 领域:系统基础设施/虚拟化沙箱

## 证据(README 行号)

> L3: NVX is an ultra-light micro-VM sandbox for running untrusted workloads with hardware-enforced
> L16: ## Quick Start
> L42: Requires KVM configured with read/write access to `/dev/kvm`.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/nvx 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 741 --> 904
    line [754, 830, 836, 838, 841, 843, 846, 848, 853, 856, 857, 856, 857, 865, 870, 872, 877, 880, 881, 884, 887, 888, 889, 891, 891]
```

2026-11-07 754 → 2026-12-08 891（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `eb8caf082b13` · [字段定义](../../DATASET.md)*
