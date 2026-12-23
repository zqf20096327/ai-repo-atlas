# trycua/cua

⭐ 36,804 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/trycua/cua) · [官网](https://cua.ai) · 组织维护

**为 AI agent 提供跨 macOS/Windows/Linux 的 GUI 自动化驱动与沙箱**

Cua 是一套面向 agent 的计算机操作基础设施：Cua Driver 提供开源原生 GUI 与浏览器自动化（CLI/MCP/SDK 三种接入方式），可在本地 macOS、Windows、Linux 上驱动桌面应用；Cua Cloud 在专用 Apple silicon 上提供可并行、每次运行前重置的 Dedicated macOS 环境；另有 Cua Spaces 桌面应用（维护模式，FSL-1.1-MIT）、Lume 本地 VM 管理、Python/TypeScript/Rust SDK 与 `cua` CLI、CUA-S1 小型专用模型研究代码，以及用于构建任务、评估 agent 并导出训练轨迹的 Cua Bench。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,149 位贡献者
- 涨星:近 1 天 **+107**(自 20261016 起算)
- 安装:pypi 包 `cua` 月下载 11,861
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- Cua Driver 以 CLI/MCP/SDK 形式向任意 agent 提供 GUI 与浏览器自动化工具
- Cua Cloud 提供专用 Apple silicon 上的 Dedicated macOS 环境，支持并行与运行间重置
- Lume 基于 Apple Virtualization.Framework 创建本地 macOS/Linux VM
- Cua Bench 支持构建任务、评估 agent 并导出训练轨迹

## 适用场景

- 让编码 agent 或 MCP 客户端操作桌面应用完成自动化任务
- 批量并行运行 agent 评估或强化学习 rollout
- 构建并评估 computer-use 任务，导出轨迹用于训练

## 场景标签

`GUI 自动化` `浏览器自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L24: |**Cua Driver**|Open-source native GUI and browser automation (CLI and MCP) for any agent|Your macOS, Windows, or L
> L52: Open-source (MIT) native GUI and browser automation for any agent. Give your agent tools to inspect and operate nat
> L170: ## CUA-S1

## 星数曲线

```mermaid
xychart-beta
    title "trycua/cua 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 32380 --> 37206
    line [32782, 32833, 32924, 33002, 33148, 33209, 33264, 33479, 33756, 33975, 34227, 34334, 34563, 34963, 35289, 35430, 35529, 35587, 35670, 35852, 35975, 36208, 36329, 36420, 36526, 36693, 36804]
```

2026-11-24 32,782 → 2026-12-23 36,804（+4,022）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f3a47a7b2f10` · [字段定义](../../DATASET.md)*
