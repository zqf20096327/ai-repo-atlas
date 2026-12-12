# BenchGrid-dev/slate

⭐ 13 · Rust · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/BenchGrid-dev/slate) · [官网](https://slate.benchgrid.dev) · 组织维护 · 中文 README

**面向人类与 AI agent 的 NixOS Linux 桌面系统**

SlateOS 是基于 NixOS 的开源桌面，Rust 编写，含对话式 shell（slash）与后台守护进程（slated）。核心机制：为 agent 提供独立 Wayland 输入席位与后台屏幕，通过无障碍树与窗口截图感知应用；启动 Claude Code 或 Codex CLI 作为后端，经 MCP 工具与 hooks 接入；提供三级审批策略、审计记录、任务快照与基于 btrfs 的文件恢复。提供镜像、NixOS flake 模块与源码构建。项目为 pre-alpha，镜像仅在虚拟机测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 专用 Wayland 席位：agent 拥有独立指针、键盘与后台屏幕
- slash shell 同界面接受自然语言、内置命令与普通 shell 命令
- slated 提供三级审批策略、审计日志与 btrfs 快照恢复
- OS Skills 提供 13 类系统任务操作指南

## 适用场景

- 让 agent 在桌面上代为执行系统管理任务
- 需要审批、审计与文件恢复机制的 agent 运行环境
- 在现有 NixOS 配置中加入 agent 桌面集成

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L20: **SlateOS is an open-source, agent-native Linux desktop built on NixOS.** It brings natural-language interaction, b
> L38: Slate launches the official **Claude Code** or **Codex** CLI and integrates through their headless interfaces and a

## 星数曲线

```mermaid
xychart-beta
    title "BenchGrid-dev/slate 星数(近 8 点)"
    x-axis ["2026-10-18", "2026-10-25", "2026-10-27", "2026-11-06", "2026-11-08", "2026-12-03", "2026-12-04", "2026-12-12"]
    y-axis "stars" 3 --> 14
    line [5, 4, 5, 4, 5, 12, 13, 13]
```

2026-10-18 5 → 2026-12-12 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1e1cd72e2f93` · [字段定义](../../DATASET.md)*
