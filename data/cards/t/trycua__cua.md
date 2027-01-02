# trycua/cua

⭐ 37,557 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/trycua/cua) · [官网](https://cua.ai) · 组织维护

**给 agent 提供跨 OS 桌面自动化驱动、沙箱与基准的开源工具集**

Cua 是一组面向 computer-use agent 的基础设施：Cua Driver 提供 MIT 协议的 GUI 与浏览器自动化工具，通过 CLI、MCP 与 SDK 暴露给任意 agent；Lume 在 Apple Silicon 上管理本地 macOS/Linux 虚拟机；cua SDK/CLI 提供沙箱创建与多语言 API（Python/TypeScript/Rust）；Cua Bench 用于构建任务、评估 agent 并导出轨迹；另有商业化的 Cua Cloud 提供专用 Apple Silicon macOS 环境，以及处于维护模式的 Cua Spaces 桌面应用（FSL-1.1-MIT）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,149 位贡献者
- 涨星:近 1 天 **+107**(自 20261016 起算)
- 安装:pypi 包 `cua` 月下载 11,861
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- Cua Driver 以 CLI/MCP/SDK 形式给 agent 提供跨 macOS/Windows/Linux 的桌面与浏览器自动化
- cua SDK 覆盖 Python/TypeScript/Rust，沙箱无需内置 agent 即可就绪
- Cua Bench 支持构建 computer-use 任务、评估 agent 并导出训练轨迹
- Lume 基于 Apple Virtualization.Framework 管理本地 macOS/Linux VM

## 适用场景

- 让编码 agent 通过 MCP 操作桌面应用完成自动化任务
- 并行运行 agent 评测或强化学习 rollout 需要隔离桌面环境
- 构建和导出 computer-use 任务的训练数据

## 场景标签

`GUI 自动化` `浏览器自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Automate any desktop with Cua Driver. Scale to Dedicated macOS environments on Cua Cloud. Cua Driver gives any agen
> L58: Open-source (MIT) native GUI and browser automation for any agent. Give your agent tools to inspect and operate nat
> L186: Build computer-use tasks, evaluate agents, and export trajectories for training. Start with a simulated task that 

## 星数曲线

```mermaid
xychart-beta
    title "trycua/cua 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33376 --> 37937
    line [33756, 33975, 34227, 34334, 34563, 34963, 35289, 35430, 35529, 35587, 35670, 35852, 35975, 36208, 36329, 36420, 36526, 36693, 36804, 36922, 37017, 37093, 37151, 37220, 37456, 37557, 37557]
```

2026-12-03 33,756 → 2027-01-02 37,557（+3,801）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `179c47f6bbf9` · [字段定义](../../DATASET.md)*
