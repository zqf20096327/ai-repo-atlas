# Sunhaiy/Reflex

⭐ 369 · TypeScript · NOASSERTION · 推送 2026-10-27 · [GitHub](https://github.com/Sunhaiy/Reflex) · [官网](https://reflex.ink/) · 个人维护 · 中文 README

**跨平台 SSH 桌面客户端：终端/SFTP/Docker/监控加 AI Agent**

基于 Electron + React 的跨平台 SSH 桌面工作台：支持多连接多会话终端（密码/私钥/跳板机认证）、SFTP 文件管理、Docker 容器与镜像管理、CPU/内存/磁盘等硬件监控。内建 Agent 工作区，用自然语言执行服务器操作，展示可见的命令、工具输出与审批流程，可配置模型、provider、上下文预算与推理力度；连接配置与凭据存储在本地。提供 Windows/macOS/Linux 安装包，开发需 Node.js >=22.12.0。去掉 Agent 后 SSH/SFTP/Docker 功能仍独立可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言 Agent 执行服务器操作，带敏感命令审批与可见工具输出
- 多 SSH 会话、跳板机认证、会话状态跨任务切换可恢复
- SFTP 文件管理与 Docker 容器/镜像/日志管理
- 本地存储连接配置与 provider 凭据

## 适用场景

- 在一个桌面应用里同时用终端、文件管理和 Docker 操作服务器
- 用自然语言让 Agent 执行并审批服务器运维命令
- 远程监控服务器的 CPU、内存、磁盘与进程

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L34: **Reflex** is a cross-platform SSH desktop client built around real server work: connect, inspect, edit, deploy, re
> L87: - Natural-language server operations with visible progress and tool output
> L71: - **Agent-native execution:** describe an outcome and follow the visible commands, progress, approvals, and results

## 星数曲线

```mermaid
xychart-beta
    title "Sunhaiy/Reflex 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 318 --> 409
    line [325, 326, 328, 331, 334, 346, 358, 361, 362, 372, 377, 382, 387, 392, 397, 402, 387, 391, 392, 381, 385, 393, 397, 401, 365, 369]
```

2026-11-27 325 → 2026-12-26 369（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-22 · 置信度 high · 依据 README sha `b161843c610b` · [字段定义](../../DATASET.md)*
