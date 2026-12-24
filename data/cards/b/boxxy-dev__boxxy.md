# boxxy-dev/boxxy

⭐ 152 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/boxxy-dev/boxxy) · [官网](https://boxxy.dev) · 个人维护

**给 Linux 用户的内置 AI 助手的终端模拟器**

Rust 编写的 GPU 渲染终端模拟器，内建 agentic AI 层 BoxxyClaw：读取终端缓冲区、记录偏好，可执行修复依赖、管理系统配置、运行脚本等操作。架构上前端（Rune UI）与宿主 D-Bus 守护进程分离，使 shell 会话、角色会话与提醒在窗口关闭或 Flatpak 沙箱环境下持续存在；含 Kitty graphics 协议、OSC 7/8/133、分屏、主题引擎，AI 层通过 rig 统一接入多提供商并支持 MCP。提供原生脚本、Flatpak、Nix 三种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内建 agentic AI 层，可读取终端缓冲区并自主执行修复依赖、管理配置、运行脚本
- GPU 渲染的纯 Rust 终端引擎（Kitty graphics、OSC 7/8/133）
- 前端与宿主 D-Bus 守护进程分离，会话在窗口关闭/沙箱下持续存在
- 统一多提供商 LLM 层与 MCP 客户端，含 FTS5 记忆召回与审批机制

## 适用场景

- 在终端内用自然语言让 AI 修复损坏的依赖或管理系统配置
- 需要一个带分屏、GPU 渲染与主题引擎的 Linux 终端
- 让 AI 角色长时间驻留会话并跨窗口保留记忆

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A self-improving Linux terminal powered by AI characters.**
> L7: Boxxy is a full terminal emulator with an agentic AI layer — **BoxxyClaw** — built directly into it. Unlike chat-win

## 星数曲线

```mermaid
xychart-beta
    title "boxxy-dev/boxxy 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 139 --> 153
    line [140, 147, 148, 149, 150, 151, 152, 151, 152, 152]
```

2026-11-25 140 → 2026-12-24 152（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7b1fadbac507` · [字段定义](../../DATASET.md)*
