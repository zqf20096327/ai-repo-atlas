# octavia-23/locode

⭐ 26 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/octavia-23/locode) · 个人维护

**低显存硬件上运行开源模型的本地 AI 编程代理（Windows）**

以 Rust 为核心的本地 AI 编程代理，含 Windows 桌面应用与 CLI 两种形态，内置 Vulkan 版 llama.cpp 运行时，无需 Node.js。面向低显存消费级硬件（README 称支持 6 GB VRAM 笔记本）提供 8 个 GGUF 模型目录、多量化选择、分片下载与硬件适配标签，支持视觉投影器、思维等级切换、审批门控的文件编辑与回滚、Git 面板、多终端及自动化验证（tsc/npm test/pytest 等）。许可为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Vulkan llama.cpp 运行时的 Rust 核心，无需 Node.js
- 8 模型 GGUF 目录与硬件适配标签（Fits/Tight/RAM offload）
- 审批门控编辑与 /undo 快照回滚、Git worktree 隔离工具
- mmproj 视觉支持与自适应 thinking 等级切换

## 适用场景

- 在 6 GB 显存笔记本上运行 35B 级量化 MoE 模型修代码
- 本地代理自动定位并修复失败测试后重跑验证
- 用桌面工作区管理 Git、多终端与代理会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Locode is a local-first AI coding agent built around a **native Rust core** (`locode-core`) shared by a **Windows de
> L72: - **Zero-setup local desktop app (Windows x64):** Download `Locode_0.7.0_x64-setup.exe` — runs the entire agent cor

## 星数曲线

```mermaid
xychart-beta
    title "octavia-23/locode 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 27
    line [15, 17, 19, 20, 21, 26, 26]
```

2026-12-24 15 → 2027-01-02 26（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `33f1563f5e4e` · [字段定义](../../DATASET.md)*
