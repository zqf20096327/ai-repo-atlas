# iyazerski/piron

⭐ 6 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/iyazerski/piron) · [官网](https://iyazerski.github.io/piron/) · 个人维护

**为 macOS/Linux/Windows 提供原生桌面编码代理运行环境**

基于 Rust 的原生桌面应用（ADE），围绕 pi 编码代理提供图形界面：安装后引导完成 pi 安装与模型供应商接入，支持桌面全窗口、⌃⌥Space 悬浮快捷窗，以及端到端加密的手机 Web 应用（可自建 relay，AES-256-GCM）。直接读取 pi 的 JSONL 会话文件（含终端启动的会话），无账号与分析埋点。提供 Tool routing、Background jobs、Browser use、Computer use 等可选代理工具开关；Linux/Windows 缺少 macOS 听写与 Computer use，Windows 上引擎与 pi 运行于 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 原生 Rust 构建，macOS 上 Apple Metal GPU 加速，后台引擎小于 30 MB、空闲 CPU 约 0%
- 桌面窗口、⌃⌥Space 悬浮快捷窗与端到端加密手机 Web 应用三端形态
- 直接读取 pi 自身的 JSONL 会话文件，无账号、无遥测
- 可选代理工具：Tool routing、Background jobs、Second opinion、Browser use、Computer use

## 适用场景

- 用图形桌面界面管理 pi 编码代理会话
- 在手机上通过加密 Web 应用继续电脑上的代理对话
- 在终端 pi 与桌面之间复用同一份本地会话记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Native Rust alternative to Electron coding-agent apps, built on Rune and powered by pi.
> L16: - **Ready right after install.** Guided first launch installs pi, connects your model provider (Anthropic, OpenAI, 
> L19: - **Local sessions, no lock-in.** Reads pi's own JSONL session files directly (including sessions started in termin

## 星数曲线

```mermaid
xychart-beta
    title "iyazerski/piron 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-05 4 → 2026-12-26 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `450f31bc2366` · [字段定义](../../DATASET.md)*
