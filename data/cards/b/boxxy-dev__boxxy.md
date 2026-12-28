# boxxy-dev/boxxy

⭐ 152 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/boxxy-dev/boxxy) · [官网](https://boxxy.dev) · 组织维护

**面向 Linux 用户的内置 AI Agent 终端模拟器**

用 Rust 编写的完整终端模拟器，内建名为 BoxxyClaw 的 agentic AI 层：读取终端缓冲区、记忆用户偏好，可自主修复依赖、管理系统配置、运行脚本；面向代码项目时会自行读取 AGENTS.md、在构建完成后回读日志，并提供按项目记忆的命令授权机制。架构上拆分为 GPU 渲染前端与宿主 D-Bus 守护进程，使会话在窗口关闭与 Flatpak 沙箱下持续存在。提供原生脚本、Flatpak 与 Nix 三种安装方式，另有 GNOME/COSMIC 桌面面板伴侣组件。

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

- 内建 agentic AI 层，读取终端缓冲并自主执行修复、配置与脚本任务
- 支持读取项目 AGENTS.md，并按项目记忆已授权命令
- GPU 渲染前端 + 宿主 D-Bus 守护进程，会话在窗口关闭后存活
- 多 provider LLM 层与 MCP 客户端（Stdio/HTTP）

## 适用场景

- 在终端里让 AI 角色盯着长构建和 dev server，出错时回读日志
- 让 AI 自主修复损坏的依赖和管理系统配置
- 作为带分屏、标签页和主题引擎的日常终端使用

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A self-improving Linux terminal powered by AI characters.**
> L7: Boxxy is a full terminal emulator with an agentic AI layer — **BoxxyClaw** — built directly into it. Unlike chat-win

## 星数曲线

```mermaid
xychart-beta
    title "boxxy-dev/boxxy 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-28"]
    y-axis "stars" 139 --> 153
    line [140, 147, 148, 149, 150, 151, 152, 151, 152, 152]
```

2026-11-29 140 → 2026-12-28 152（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3555ab13db58` · [字段定义](../../DATASET.md)*
