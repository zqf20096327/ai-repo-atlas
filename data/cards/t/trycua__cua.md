# trycua/cua

⭐ 37,017 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/trycua/cua) · [官网](https://cua.ai) · 组织维护

**为 AI agent 提供跨平台桌面 GUI 自动化与沙箱的工具集**

包含多个组件：Cua Driver 提供 MIT 许可的 macOS/Windows/Linux 原生 GUI 与浏览器自动化工具，通过 CLI、MCP 或类型化 SDK 供 agent 调用；Lume 基于 Apple Virtualization.Framework 管理本地 macOS/Linux 虚拟机；Cua SDK/CLI 提供 Python/TypeScript/Rust 的沙箱 API；Cua Bench 用于构建任务、评估 agent 并导出轨迹；另有 CUA-S1 专项小模型研究发布与 Cua Cloud 托管环境。Cua Spaces 桌面应用处于维护模式，源码为 FSL-1.1-MIT。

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

- Cua Driver 通过 CLI/MCP/SDK 提供 macOS、Windows、Linux 桌面自动化工具
- Lume 在 Apple Silicon 上管理本地 macOS/Linux 虚拟机
- Python/TypeScript/Rust 三语言 SDK 与 `cua` CLI
- Cua Bench 构建 computer-use 任务、评估 agent 并导出训练轨迹

## 适用场景

- 让编码 agent 通过 MCP 操作桌面应用和浏览器
- 为 agent 并行运行创建隔离的 macOS/Linux 沙箱
- 构建 computer-use 任务并评估 agent 表现

## 场景标签

`GUI 自动化` `浏览器自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Automate any desktop with Cua Driver. Scale to Dedicated macOS environments on Cua Cloud. Cua Driver gives any agen
> L59: Open-source (MIT) native GUI and browser automation for any agent. Give your agent tools to inspect and operate nat
> L197: ## Cua Bench

## 星数曲线

```mermaid
xychart-beta
    title "trycua/cua 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 32425 --> 37330
    line [32833, 32924, 33002, 33148, 33209, 33264, 33479, 33756, 33975, 34227, 34334, 34563, 34963, 35289, 35430, 35529, 35587, 35670, 35852, 35975, 36208, 36329, 36420, 36526, 36693, 36804, 36922]
```

2026-11-25 32,833 → 2026-12-24 36,922（+4,089）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dcc9d24f384f` · [字段定义](../../DATASET.md)*
