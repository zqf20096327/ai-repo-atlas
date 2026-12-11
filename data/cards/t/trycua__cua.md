# trycua/cua

⭐ 35,289 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/trycua/cua) · [官网](https://cua.ai) · 组织维护

**为 computer-use agent 提供跨 OS 自动化驱动、沙箱与评测基准**

面向 computer-use agent 开发的多组件仓库：Cua Driver 提供在 macOS/Windows/Linux 上检查与操作原生应用和浏览器的工具（CLI/MCP/SDK 接入）；Lume 基于 Apple Virtualization.Framework 管理本地 macOS/Linux VM；cua SDK/CLI 提供 Python/TypeScript/Rust 沙箱 API 与 gVisor 容器；CUA-S1 是表单决策小型模型的研究发布（权重在 Hugging Face）；Cua Bench 用于构建任务、评测 agent 并导出训练轨迹。Spaces 应用为 source-available（FSL-1.1-MIT），有付费档位；其余组件 MIT。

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

- Cua Driver 支持 macOS/Windows/Linux 三平台桌面自动化，可经 CLI/MCP/SDK 接入
- cua SDK 提供 Python/TypeScript/Rust 三语言沙箱 API，沙箱内无需 agent
- Cua Bench 构建任务、评测 agent 并导出训练用轨迹
- Lume 在 Apple Silicon 上用 Virtualization.Framework 管理 macOS/Linux VM

## 适用场景

- 让 agent 在沙箱桌面中操作真实应用完成图形界面任务
- 为 computer-use agent 搭建训练与评测环境
- 在 Apple Silicon 上创建和管理本地 macOS/Linux 虚拟机

## 场景标签

`GUI 自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Combine your existing computers into one supercomputer. Cua Spaces: your computers, shared by your team and its age
> L71: Give your agent tools to inspect and operate native desktop apps and browsers on macOS, Windows, and Linux. Connect
> L163: Build computer-use tasks, evaluate agents, and export trajectories for training. Start with a simulated task that 

## 星数曲线

```mermaid
xychart-beta
    title "trycua/cua 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 31948 --> 35592
    line [32251, 32305, 32345, 32388, 32454, 32533, 32611, 32683, 32712, 32749, 32782, 32833, 32924, 33002, 33148, 33209, 33264, 33479, 33756, 33975, 34227, 34334, 34563, 34963, 35289, 35289]
```

2026-11-12 32,251 → 2026-12-11 35,289（+3,038）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `54107191f911` · [字段定义](../../DATASET.md)*
