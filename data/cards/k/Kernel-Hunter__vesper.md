# Kernel-Hunter/vesper

⭐ 13 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Kernel-Hunter/vesper) · 个人维护 · 中文 README

**终端与桌面的 AI 编码代理：计划、改码、自检、可撤销**

Vesper 是运行在终端（附带 Electron 桌面应用）的 AI 编码代理：读取、搜索并编辑文件，经允许后运行命令，可在项目间移动会话。关键机制包括：先计划后执行的 plan 模式、多步任务的任务清单、编辑前备份支持 /undo 与 /checkpoints 回滚、/git 自动逐轮提交与 worktree 隔离并行会话、每次编辑后运行用户配置的检查命令（失败自动重试至三次）、跨会话记忆、会话保存与恢复。支持 17 个模型供应商或经 Ollama 使用本地模型。安装脚本自动带 uv 与 Python，无需管理员权限，支持每日自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- plan 模式 + 任务清单 + /undo、/rewind、/checkpoints 多层回滚
- /git auto 每轮自动提交与 /git worktree 隔离并行会话
- 每次编辑后运行检查命令，失败自动修复重试至三次
- 17 个模型供应商，或经 Ollama 本地运行

## 适用场景

- 在终端里让 AI 定位并修复失败的测试
- 并行开启多个会话改同一仓库且互不干扰
- 让 AI 改完代码后自动跑测试并自我修复
- 用本地模型离线进行编码辅助

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **An AI coding agent for your terminal, with a desktop app.**
> L12: and see exactly what the agent did. Use it with 17 model providers, or local models through Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "Kernel-Hunter/vesper 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-28", "2026-12-29"]
    y-axis "stars" 5 --> 14
    line [6, 13, 13]
```

2026-12-10 6 → 2026-12-29 13（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `653ae4a11d64` · [字段定义](../../DATASET.md)*
