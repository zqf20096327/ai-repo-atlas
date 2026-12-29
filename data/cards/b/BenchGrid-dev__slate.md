# BenchGrid-dev/slate

⭐ 13 · Rust · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/BenchGrid-dev/slate) · [官网](https://slate.benchgrid.dev) · 组织维护 · 中文 README

**为人类与 AI agent 设计的 NixOS Linux 桌面**

基于 NixOS 的开源 Linux 桌面发行版（含 Slate runtime 与桌面配置两部分）。通过专用 Wayland 输入席位给 agent 独立的指针、键盘与后台屏幕，agent 可在用户不看的第二输出上操作应用；启动官方 Claude Code 或 Codex CLI 并以无头接口集成，也可接入自备 API key 的网关。slash shell 在同一界面接受自然语言任务与普通命令，slated 提供任务记录、分级审批、btrfs 文件恢复与审计。提供图形安装器、虚拟机镜像与 flake 模块，当前为 pre-alpha（0.3.5）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 专用 Wayland seat 为 agent 提供独立指针、键盘与后台屏幕
- 启动官方 Claude Code / Codex CLI，也支持自备 API key 的网关接入
- slash shell 混合自然语言任务与 shell 命令，/undo 从 btrfs 快照恢复
- slated 提供审批分级、审计记录与锁屏行为等系统级安全设置

## 适用场景

- 让 agent 在后台代我操作桌面应用和终端，不打断我的编辑器
- 用自然语言整理文件、查磁盘占用、排布窗口等系统任务
- 需要审批、审计与可恢复机制地让 agent 改动系统配置
- 在虚拟机里试用一个 agent 集成的完整桌面环境

## 场景标签

`编码 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: **SlateOS is an open-source, agent-native Linux desktop built on NixOS.** It brings natural-language interaction, b
> L26: The central idea is simple: **an agent should have its own place on your desktop.** Slate gives it a dedicated Wayl
> L64: Slate launches the official **Claude Code** or **Codex** CLI and integrates through their headless interfaces and a

## 星数曲线

```mermaid
xychart-beta
    title "BenchGrid-dev/slate 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-03", "2026-12-04", "2026-12-29"]
    y-axis "stars" 3 --> 14
    line [4, 5, 12, 13, 13]
```

2026-11-07 4 → 2026-12-29 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3c2d39185243` · [字段定义](../../DATASET.md)*
