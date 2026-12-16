# apache/maka

⭐ 6,039 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/apache/maka) · 组织维护 · 中文 README

**本地优先的终端/桌面 agent 工作区，完整记录每次运行**

Apache 孵化项目，提供面向终端与桌面的本地 agent 工作区。后台 Rust 运行时 Host 负责模型执行、沙箱、权限控制与 SQLite 状态存储，对每次运行、审批和工具收据生成可审计记录。CLI 与原生桌面窗口共用同一 NSH 工作台 UI 与 Host 进程，窗口关闭后后台任务继续运行。构建需 Rust、Node.js 24+、npm 与 just；Linux 桌面 shell 需 GLib/Pango/GTK4 开发包与 bubblewrap，也可仅构建 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Rust Host 统一管理模型执行、沙箱、权限与 SQLite 状态
- event-sourcing 式记录每次运行、审批与工具收据
- CLI 与桌面 shell 共用同一 Host 进程与 NSH 工作台 UI
- 提供 V8/Python 沙箱、Computer Use 与 npm 启动器

## 适用场景

- 在本地终端或桌面运行 agent 并留存可审计运行记录
- 需要沙箱隔离与权限控制的 agent 任务执行
- 通过插件 SDK 为 Host 与 UI 开发扩展插件
- 在容器化环境中对原生 Host 运行评测

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Apache Maka (Incubating) is a local-first agent workspace for the terminal and desktop. A background Rust Runtime Ho
> L51: |plugins/|Agent runtime, workspace tools, skills, settings, interactions, and shared domain contracts|

## 星数曲线

```mermaid
xychart-beta
    title "apache/maka 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 5972 --> 6045
    line [5978, 5980, 5987, 5996, 5995, 5996, 5997, 6000, 6005, 6011, 6014, 6017, 6021, 6026, 6031, 6030, 6028, 6027, 6029, 6033, 6032, 6035, 6036, 6039]
```

2026-11-17 5,978 → 2026-12-16 6,039（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `6853316cb38a` · [字段定义](../../DATASET.md)*
