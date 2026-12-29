# YuOS-Labs/Yu-OS

⭐ 15 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/YuOS-Labs/Yu-OS) · [官网](https://yuos.io) · 组织维护

**以系统级 AI agent 为核心的 Linux 操作系统**

基于 Ubuntu/Debian 内核的 Linux 发行版，将 AI agent 作为特权系统服务运行而非独立应用：agent 可读取进程、日志、网络与资源状态来回答系统诊断问题，具备跨应用持久记忆，并通过能力检查与用户批准约束特权操作。内置模型层供应用经 yuos-sdk（Rust/Python/Node/Go）调用，本地硬件可运行时用本地模型，否则回落云端 API。提供 APT 签名包、WSL 包、Docker 镜像、QEMU/ISO/VM 及裸机安装路径，项目处于活跃开发期，架构与 API 可能大幅变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- AI 以特权系统服务运行，可读取进程/日志/网络/资源做诊断
- 跨应用持久记忆，用户可逐条查看与遗忘
- 内置模型层：应用经 yuos-sdk 调用本地或云端模型，无需各自集成
- 特权操作经能力检查与用户批准，返回结构化机器可读数据

## 适用场景

- 用自然语言诊断网络变慢、应用崩溃等系统问题
- 让单个 agent 跨多个应用组合执行工作流
- 为应用开发接入系统统一模型层而不自建集成
- 在桌面、WSL、VM 或裸机上运行 agent 原生系统

## 场景标签

`工作流自动化` `AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: - **The AI is part of the system, not an app on top of it.** It runs as a
> L244: Call structured system primitives directly, or ask the built-in agent to choose
> L251: yu agent ask "why is my network so slow right now?"

## 星数曲线

```mermaid
xychart-beta
    title "YuOS-Labs/Yu-OS 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-24", "2026-12-28", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-16 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `090922ec48d0` · [字段定义](../../DATASET.md)*
