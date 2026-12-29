# YuOS-Labs/Yu-OS

⭐ 15 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/YuOS-Labs/Yu-OS) · [官网](https://yuos.io) · 组织维护

**面向消费者的 agent 原生 Linux 操作系统**

一个以系统级 AI agent 为核心特性的 Linux 发行版，可装在 Ubuntu 之上或整机安装。内置 Yu Agent 以特权系统服务运行，可读取进程、日志、网络与资源状态回答系统诊断问题，具备跨应用持久记忆、能力检查与审计记录。提供 yuos-sdk（Rust/Python/Node/Go）供应用发布能力并调用内置模型层（本地或云端后端）。目前处于活跃开发期，架构与 API 可能显著变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 系统级 agent 以特权服务运行，可诊断进程/日志/网络/资源
- 跨应用持久记忆，可逐项查看与遗忘
- yuos-sdk 支持应用声明能力并被 agent 组合调用
- 本地模型优先，硬件不足时回落云端 API

## 适用场景

- 自然语言诊断系统问题（网络慢、应用崩溃、磁盘占用）
- 在 Ubuntu 上体验 agent 驱动的桌面环境
- 开发可被系统 agent 发现和调用的应用

## 场景标签

`AI 助手` `Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20: - **The AI is part of the system, not an app on top of it.** It runs as a
> L44: - **Local-first.** The system's intelligence belongs on your own machine, not
> L87: Install the signed `yuos-core` package (`yu`, `yuosd` and the built-in Yu Agent)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `7960dda29abe` · [字段定义](../../DATASET.md)*
