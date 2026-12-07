# BrokkAi/mjolnir

⭐ 133 · Rust · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/BrokkAi/mjolnir) · [官网](https://mjolnir.slopcop.com/) · 组织维护

**统一管理多个 AI 编码 Agent 的终端/Web 控制台**

面向需要同时运行多个编码 Agent 的开发者：提供终端仪表盘与后台服务，管理 Claude Code、Codex、Kimi Code 等 ACP 编码 Agent。关键机制包括会话持久化（关闭终端后继续运行）、会话检查点迁移（跨账号/跨机器移动）、隔离工作区、订阅配额监控、跨 Agent 委派与独立代码审查。默认通过托管分类器 Jev 判断 Agent 状态，可关闭；Linux 需 glibc 2.28+，Windows 需走 WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话持久化与检查点迁移：跨账号、跨 Agent、跨机器移动会话
- 本地/容器/SSH/EC2 多种运行目标，远程主机仅需 SSH
- 配额视图（mj quota/mj hosts）与限流后自动恢复
- CLI（mj new/prompt/wait）、HTTP API 与 ACP 编辑器接口

## 适用场景

- 同时看管多个仓库上的多个编码 Agent 会话
- 离开电脑后让 Agent 会话继续运行并在完成时收到通知
- 按账号查看剩余订阅配额并跨账号调度任务
- 用独立审查 Agent 检查已提交的代码

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Mjolnir (`mj`) is a terminal dashboard and background service for Claude Code,
> L34: - **Sessions outlive your terminal.** Detach, close the window, or restart the
> L56: - **Scriptable.** Drive sessions with `mj new`, `mj prompt`, `mj wait`, an HTTP
> L130: Mjolnir is free and open source, built by the engineers at

## 星数曲线

```mermaid
xychart-beta
    title "BrokkAi/mjolnir 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 102 --> 135
    line [104, 114, 115, 118, 117, 120, 121, 119, 120, 121, 122, 123, 124, 125, 132, 133, 133]
```

2026-11-07 104 → 2026-12-07 133（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9a869b46f77d` · [字段定义](../../DATASET.md)*
