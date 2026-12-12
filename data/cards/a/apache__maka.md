# apache/maka

⭐ 6,032 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/apache/maka) · 组织维护

**面向终端与桌面的本地优先 agent 工作台，记录完整执行轨迹**

本地优先的终端与桌面 agent 工作台：后台 Rust Runtime Host 负责模型执行、沙箱、权限与 SQLite 状态，记录每次运行、审批与工具回执形成可审计档案。提供 NSH workbench UI、CLI、ACP server 与原生桌面窗口（macOS .app/Windows .exe/Linux），CLI 与桌面共享同一 Host 进程，关窗后任务后台继续。源码以 git clone + just 构建，亦提供 npm 平台二进制分发；Apache 孵化项目，官方发布为签名源码包。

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

- Rust Runtime Host 统一管理模型执行、沙箱、权限与 SQLite 状态
- 事件溯源式审计：记录每次运行、审批与工具回执
- 终端与桌面共享同一 Host 进程，后台任务持续运行
- V8/Python 沙箱与 Linux bubblewrap 命令沙箱隔离

## 适用场景

- 在本地终端管理 agent 会话并保留完整审计记录
- 通过 ACP server 接入宿主环境运行 agent 工作流
- 在 Linux/macOS/Windows 桌面运行原生 agent 工作台

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Apache Maka (Incubating) is a local-first agent workspace for the terminal and desktop. A background Rust Runtime Ho
> L51: |plugins/|Agent runtime, workspace tools, skills, settings, interactions, and shared domain contracts|
> L53: |products/eval/|Containerized Harbor evaluation runner against the native Host|

## 星数曲线

```mermaid
xychart-beta
    title "apache/maka 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 5958 --> 6039
    line [5964, 5966, 5968, 5978, 5980, 5987, 5996, 5995, 5996, 5997, 6000, 6005, 6011, 6014, 6017, 6021, 6026, 6031, 6030, 6028, 6027, 6029, 6033, 6032]
```

2026-11-13 5,964 → 2026-12-12 6,032（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `03d6cb4ee4ba` · [字段定义](../../DATASET.md)*
