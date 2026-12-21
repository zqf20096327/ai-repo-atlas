# trycua/cua

⭐ 36,526 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/trycua/cua) · [官网](https://cua.ai) · 组织维护

**给 agent 提供跨 macOS/Windows/Linux 桌面 GUI 自动化的开源驱动与 SDK**

Cua 是一套面向 agent 的计算机操作基础设施：Cua Driver 提供 macOS/Windows/Linux 上的原生 GUI 与浏览器自动化（CLI/MCP/SDK 三种接入方式），支持后台投递避免抢占鼠标与焦点；Lume 基于 Apple Virtualization.Framework 管理本地 VM；Cua SDK 提供 Python/TypeScript/Rust 的沙箱 API；Cua Bench 用于构建 computer-use 任务、评测 agent 并导出训练轨迹；另含 CUA-S1 小型专用模型研究代码与托管 macOS 云环境。Driver 为 MIT 开源，Spaces 应用处于维护模式（FSL-1.1-MIT）。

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

- Cua Driver 通过 CLI/MCP/SDK 为任意 agent 提供原生 GUI 与浏览器自动化
- 支持后台操作：不移动指针、不抢占焦点的投递方式（平台支持范围内）
- Lume 在 Apple Silicon 上用 Virtualization.Framework 创建本地 macOS/Linux VM
- Cua Bench 支持构建任务、评测 agent、导出训练轨迹

## 适用场景

- 让 coding agent 或 MCP 客户端操作桌面应用完成自动化任务
- 并行运行多套隔离 macOS 桌面做评测或强化学习 rollout
- 构建并验证 computer-use 基准任务并导出轨迹数据

## 场景标签

`GUI 自动化` `浏览器自动化` `模型评测` `强化学习` · 领域:效率与自动化

## 证据(README 行号)

> L24: |**Cua Driver**|Open-source native GUI and browser automation (CLI and MCP) for any agent|Your macOS, Windows, or L
> L52: Open-source (MIT) native GUI and browser automation for any agent. Give your agent tools to inspect and operate nat
> L48: Bring your own agent and model, or explore CUA-S1 for specialized decisions. Cua provides the computer and automati

## 星数曲线

```mermaid
xychart-beta
    title "trycua/cua 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 32372 --> 36903
    line [32749, 32782, 32833, 32924, 33002, 33148, 33209, 33264, 33479, 33756, 33975, 34227, 34334, 34563, 34963, 35289, 35430, 35529, 35587, 35670, 35852, 35975, 36208, 36329, 36420, 36526]
```

2026-11-22 32,749 → 2026-12-21 36,526（+3,777）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `806f759d276f` · [字段定义](../../DATASET.md)*
