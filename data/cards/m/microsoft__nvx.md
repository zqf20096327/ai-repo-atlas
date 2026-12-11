# microsoft/nvx

⭐ 897 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/microsoft/nvx) · 组织维护

**面向 Agent 工作负载的跨平台微型虚拟机沙箱**

NVX 基于微软 OpenVMM 构建，以硬件强制隔离运行不可信工作负载，客户机为 Linux。由 MSR 系统研究组与 Azure Research（Systems）联合开发，源自 Nanvix 系统研究成果。安装需 Git 与 Rust（rustup/Cargo），从源码克隆编译；也提供预编译包下载，可用 `nvx download` 获取新版本，或直接解包运行 `bin/nvx` 而无需 Rust。支持 Linux/KVM、Linux/MSHV、Windows/WHP 三种虚拟化后端，预置 Alpine、Ubuntu、Azure Linux 三种用户态，并提供 nvx 库供程序自行启动 microVM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 OpenVMM 的硬件强制隔离 micro-VM 沙箱
- 支持 KVM、MSHV、Windows Hypervisor Platform 三种后端
- 预置 Alpine/Ubuntu/Azure Linux 用户态，首个 microVM 启动打印 NVX-GUEST-BOOT-OK 并打开 root shell
- 提供 nvx Rust crate 与库指南，可在自有程序中启动 microVM

## 适用场景

- 为不可信的 Agent 工作负载提供隔离执行环境
- 在 Linux 或 Windows 上以微型虚拟机运行 Linux 客户机
- 通过 nvx 库在自有程序中集成 microVM 启动、恢复与重连

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: NVX is an ultra-light micro-VM sandbox for running untrusted workloads with hardware-enforced
> L16: ## Quick Start
> L42: Requires KVM configured with read/write access to `/dev/kvm`.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/nvx 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 830 --> 903
    line [836, 838, 841, 843, 846, 848, 853, 856, 857, 856, 857, 865, 870, 872, 877, 880, 881, 884, 887, 888, 889, 891, 896, 897, 897]
```

2026-11-12 836 → 2026-12-11 897（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2e8f8b4db545` · [字段定义](../../DATASET.md)*
