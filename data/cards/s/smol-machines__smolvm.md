# smol-machines/smolvm

⭐ 7,490 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/smol-machines/smolvm) · [官网](https://smolmachines.com) · 组织维护 · 中文 README

**为 AI Agent 提供可嵌入、可分支的本地 microVM 沙箱**

smolvm 是一个用 Rust 构建的 microVM 运行时，基于 libkrun 与 Hypervisor.framework/KVM/Windows Hypervisor Platform，为每个工作负载提供独立内核的硬件隔离虚拟机。面向在本地安全运行 AI Agent 代码的开发者，支持秒级启动、运行中机器的检查点保存、复制与分支（copy-on-write）、打包为可移植的 .smolmachine 文件，以及通过 Node/Python/Rust/Go SDK 的 Machine API 在自己代码中嵌入虚拟机。默认关闭网络，可用 --allow-host 等限制出口，支持凭据替换。macOS Apple Silicon、Linux（需 KVM）与 Windows（需 WHP）可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个工作负载独立 VM 与内核的硬件隔离沙箱，网络默认关闭并可限制出口主机
- 运行中机器可保存检查点、回退并分支为 copy-on-write 子机，检查点可跨主机恢复
- 提供 Node/Python/Rust/Go SDK，单 Machine API 无 daemon 嵌入调用
- 机器可打包为单个 .smolmachine 文件推送到 OCI registry 或作为自包含可执行文件运行

## 适用场景

- 在本地沙箱中安全执行 AI Agent 生成的代码
- 为不同项目创建可打包分发的可移植开发环境
- 在嵌入应用时通过 SDK 程序化创建与驱动虚拟机
- 对不受信工作负载按最小需求授予挂载、端口与网络权限

## 场景标签

 · 领域:虚拟化/Agent 基础设施

## 证据(README 行号)

> L14: **Branchable microVMs for AI agents.**
> L123: Each workload runs in a hardware-virtualized VM with its own guest kernel on Hypervisor.framework (macOS), KVM (Li

## 星数曲线

```mermaid
xychart-beta
    title "smol-machines/smolvm 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7191 --> 7517
    line [7218, 7222, 7236, 7251, 7262, 7272, 7289, 7300, 7304, 7313, 7325, 7342, 7346, 7349, 7353, 7355, 7372, 7388, 7396, 7405, 7430, 7442, 7449, 7456, 7466, 7483, 7490]
```

2026-11-27 7,218 → 2026-12-26 7,490（+272）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `248efaabf5ff` · [字段定义](../../DATASET.md)*
