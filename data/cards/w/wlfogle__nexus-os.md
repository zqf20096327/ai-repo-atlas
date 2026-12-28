# wlfogle/nexus-os

⭐ 12 · Rust · 推送 2026-12-18 · [GitHub](https://github.com/wlfogle/nexus-os) · 个人维护

**面向 AI/ML 工作负载的自研 Rust 微内核操作系统**

从零编写的 Rust 微内核操作系统，通过 Limine 协议启动，不基于 Linux/glibc。提供 laptop/tiamat/bahamut 三个构建目标，覆盖控制中心、媒体/文件共享主机与树莓派边缘配置。已完成启动、调度器、IPC、ring-3 用户进程、文件系统与交互 shell 等阶段，其中包含 AI Core（nexus.ai）组件；roadmap 计划经 VirtIO-vsock 对接 Ollama HTTP。当前 v0.6.0，AI 相关能力尚未完整落地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 微内核，Limine 启动，三个硬件目标单一代码库
- 已完成调度器、IPC、syscall、ring-3 进程与 FAT32 文件系统
- 包含 AI Core（nexus.ai）组件与 Ollama 服务挂载点
- 提供 QEMU/KVM 虚拟机测试脚本

## 适用场景

- 在虚拟机中测试自研内核的启动与 ring-3 用户程序
- 为边缘设备构建轻量 AArch64 系统镜像
- 研究微内核的 IPC 与系统调用实现

## 场景标签

 · 领域:操作系统/系统软件

## 证据(README 行号)

> L3: > **The world's first AI-native operating system.**
> L15: |**laptop**|x86_64|4–64 GB|Control center: framebuffer, NexusTerminal, Cockpit/Ollama/Stella/Max Jr. hooks|
> L83: |5.4|**Next**|Boot from installed disk (OVMF); VirtIO-vsock → Ollama HTTP|—|

## 星数曲线

```mermaid
xychart-beta
    title "wlfogle/nexus-os 星数(近 6 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 15
    line [11, 10, 14, 13, 12, 12]
```

2026-12-06 11 → 2026-12-28 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `659f8df4681b` · [字段定义](../../DATASET.md)*
