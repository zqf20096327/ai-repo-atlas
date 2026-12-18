# apache/maka

⭐ 6,048 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/apache/maka) · [官网](https://maka.apache.org) · 组织维护 · 中文 README

**本地优先的 agent 工作区：记录每次执行与工具回执**

面向终端与桌面的本地优先 agent 工作区。后台 Rust Runtime Host 负责模型执行、沙箱、权限与 SQLite 状态，将每次运行、审批与工具回执写入可审计记录。提供终端 workbench 与桌面窗口两种外壳，共用同一 Host 进程；包含 NSH workbench UI、CLI、ACP server、插件 SDK、V8/Python 沙箱及容器化评测运行器。以 Apache 源码归档为官方发布，另有 npm 包装的平台二进制。构建需 Rust/Node.js 等工具链，Linux 桌面壳依赖 GTK4 等开发包。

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

- Rust Runtime Host 统一管理模型执行、沙箱与权限
- SQLite 事件日志完整记录每次运行、审批与工具回执
- 终端与桌面外壳运行同一 workbench UI，关窗后台继续执行
- 提供 plugin-sdk 与容器化 Harbor 评测运行器

## 适用场景

- 在本地终端运行 agent 并保留完整执行审计记录
- 为 agent 开发插件并接入 Host 与 UI
- 对 agent 在原生 Host 上做容器化评测

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Apache Maka (Incubating) is a local-first agent workspace for the terminal and desktop. A background Rust Runtime Ho
> L50: |platform/|Plugin kernel, SQLite event log, Host runtime, V8/Python sandboxes, OS isolation, and Computer Use|
> L51: |plugins/|Agent runtime, workspace tools, skills, settings, interactions, and shared domain contracts|

## 星数曲线

```mermaid
xychart-beta
    title "apache/maka 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 5982 --> 6048
    line [5987, 5996, 5995, 5996, 5997, 6000, 6005, 6011, 6014, 6017, 6021, 6026, 6031, 6030, 6028, 6027, 6029, 6033, 6032, 6035, 6036, 6039, 6041, 6043]
```

2026-11-19 5,987 → 2026-12-18 6,043（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a279e0a2cd48` · [字段定义](../../DATASET.md)*
