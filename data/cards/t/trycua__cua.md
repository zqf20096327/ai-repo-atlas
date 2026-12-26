# trycua/cua

⭐ 37,093 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/trycua/cua) · [官网](https://cua.ai) · 组织维护

**给 AI agent 提供桌面 GUI 与浏览器自动化工具及沙箱环境**

Cua 是一组面向 agent 的桌面自动化基础设施：Cua Driver 以 MIT 许可提供 macOS/Windows/Linux 上的原生 GUI 与浏览器自动化，经 CLI、MCP 或类型化 SDK 交付；Cua Cloud 在专用 Apple Silicon 上提供隔离 macOS 环境用于并行运行；Lume 基于 Apple Virtualization.Framework 管理本地 VM；Cua SDK/CLI 提供 Python/TypeScript/Rust 沙箱 API；Cua Bench 用于构建任务、评测 agent 并导出轨迹；另含处于维护模式的 Cua Spaces 桌面应用与 CUA-S1 小型模型研究代码。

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

- Cua Driver 提供 macOS/Windows/Linux 原生 GUI 与浏览器自动化（CLI/MCP/SDK）
- Python、TypeScript、Rust 三种语言的沙箱 SDK，支持 gVisor 容器与本地 VM
- Cua Bench 构建计算机使用任务、评测 agent 并导出训练轨迹
- CUA-S1 小型专用模型的训练与评测源码（MIT，权重托管于 Hugging Face）

## 适用场景

- 让编码 agent 或 MCP 客户端操作桌面应用完成 GUI 任务
- 批量创建隔离桌面环境并行运行 agent 评测
- 构建并评估 computer-use 任务、导出轨迹用于训练

## 场景标签

`GUI 自动化` `浏览器自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Automate any desktop with Cua Driver. Scale to Dedicated macOS environments on Cua Cloud. Cua Driver gives any agen
> L59: Open-source (MIT) native GUI and browser automation for any agent. Give your agent tools to inspect and operate nat
> L77: Using a coding agent, MCP client, or custom harness? Find your integration. Cua Driver is standalone: it needs no C

## 星数曲线

```mermaid
xychart-beta
    title "trycua/cua 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 32593 --> 37502
    line [33002, 33148, 33209, 33264, 33479, 33756, 33975, 34227, 34334, 34563, 34963, 35289, 35430, 35529, 35587, 35670, 35852, 35975, 36208, 36329, 36420, 36526, 36693, 36804, 36922, 37017, 37093]
```

2026-11-27 33,002 → 2026-12-26 37,093（+4,091）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ea039eb7336d` · [字段定义](../../DATASET.md)*
