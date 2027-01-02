# smol-machines/smolvm

⭐ 7,531 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/smol-machines/smolvm) · [官网](https://smolmachines.com) · 组织维护

**为本地安全运行 AI Agent 提供可嵌入、可分支的 microVM 运行时**

smolvm 是一个以库形式（libkrun 为 VMM）提供 microVM 的开源运行时，面向需要在本地沙箱中运行 Agent 代码的开发者：每个工作负载运行在硬件虚拟化、独立内核的 VM 中，网络默认关闭并支持按主机白名单放行与凭据占位替换。支持亚秒级启动、检查点/回滚/写时复制分支、打包为单个 .smolmachine 文件或自包含可执行文件，并提供 Node/Python/Rust/Go 四种 SDK 将 Machine API 嵌入自有代码。Apache-2.0 许可，由 @binsquare 维护。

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

- 每个工作负载独立 VM 与内核，网络默认关闭、支持 egress 白名单与凭据占位
- 运行中机器可检查点保存、回滚并分支为写时复制副本
- 可打包为 .smolmachine 或自包含可执行文件，推送至 OCI registry
- Node/Python/Rust/Go SDK 无守护进程嵌入自有进程

## 适用场景

- 为 AI Agent 的代码执行提供本地硬件隔离沙箱
- 为应用嵌入可编程的一次性 VM 执行环境
- 构建便携可分发的开发环境镜像
- 在无 Docker 守护进程的环境直接启动 OCI 镜像

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: **Branchable microVMs for AI agents.**
> L123: Each workload runs in a hardware-virtualized VM with its own guest kernel on Hypervisor.framework (macOS), KVM (Li

## 星数曲线

```mermaid
xychart-beta
    title "smol-machines/smolvm 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7265 --> 7555
    line [7289, 7300, 7304, 7313, 7325, 7342, 7346, 7349, 7353, 7355, 7372, 7388, 7396, 7405, 7430, 7442, 7449, 7456, 7466, 7483, 7490, 7495, 7504, 7518, 7529, 7531, 7531]
```

2026-12-04 7,289 → 2027-01-02 7,531（+242）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `8ca1df84541a` · [字段定义](../../DATASET.md)*
