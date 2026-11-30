# smol-machines/smolvm

⭐ 7,251 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/smol-machines/smolvm) · [官网](https://smolmachines.com) · 组织维护 · 中文 README

**为本地 AI Agent 提供可嵌入、可分支的轻量虚拟机沙箱**

以库形式嵌入应用的 microVM 运行时，基于 libkrun 与各平台硬件虚拟化（Hypervisor.framework/KVM/WHP），每个工作负载运行独立内核的 VM。支持亚秒启动、弹性内存、OCI 镜像直启（无需 Docker daemon）、运行中机器的检查点/回退/写时复制分支、打包为单一 .smolmachine 文件或自包含可执行文件，并经 Node/Python/Rust/Go SDK 的 Machine API 驱动。安全机制包括默认关闭网络、出口主机白名单与凭据占位替换。GPU 加速尚不可用。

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

- 检查点可捕获 RAM/CPU/磁盘，支持跨 arm64 macOS/Linux 恢复与写时复制分支
- 任意 OCI 镜像可启动为 microVM，无需 Docker daemon
- 出口控制：--allow-host 白名单与凭据占位替换（代码可用凭据但读不到）
- 提供 Node/Python/Rust/Go 四种 SDK，进程内无 daemon

## 适用场景

- 让 AI Agent 在硬件隔离沙箱中执行代码
- 在笔记本或自有服务器上创建可移植的开发环境
- 运行不可信工作负载时限制其网络出口与凭据访问

## 场景标签

 · 领域:虚拟化/Agent 基础设施

## 证据(README 行号)

> L14: **Branchable microVMs for AI agents.**
> L123: Each workload runs in a hardware-virtualized VM with its own guest kernel on Hypervisor.framework (macOS), KVM (Li

## 星数曲线

```mermaid
xychart-beta
    title "smol-machines/smolvm 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 6786 --> 7293
    line [6849, 6862, 6875, 6884, 6886, 6894, 6828, 7037, 7061, 7081, 7096, 7097, 7100, 7107, 7120, 7128, 7138, 7144, 7154, 7157, 7175, 7193, 7209, 7218, 7222, 7236, 7251]
```

2026-10-28 6,849 → 2026-11-30 7,251（+402）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `b7b551fff06b` · [字段定义](../../DATASET.md)*
