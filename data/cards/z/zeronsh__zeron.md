# zeronsh/zeron

⭐ 4,011 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/zeronsh/zeron) · [官网](https://zeron.sh) · 个人维护 · 中文 README

**本地控制面板：统一管理多个编程 agent 会话**

为 Claude Code、Codex、Cursor、Devin 等编程 agent 提供本地控制平面：桌面端（Rust 原生、Luau UI 插件机制）与 CLI（Linux 无头模式，后台服务存活重启）两种形态，支持在本地启动、跟随与驱动 agent 会话；默认无账户、无网络连接，会话保留在设备上；可选登录后实现多设备同步，同步设备间可互读写工作区文件。提供 macOS/Windows 安装包与 Linux 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面应用与 Linux 无头 CLI 两种运行形态
- 本地优先：无需账户与网络，会话留在设备上
- 可选多设备同步，跨设备接续 agent 会话
- 支持 zgx 原生 Rust + Luau UI 的插件、模板与主题

## 适用场景

- 在一处界面管理多个编程 agent 的会话
- 在 VPS 上让 agent 关机后持续运行
- 多台设备间接续同一 agent 会话

## 场景标签

 · 领域:开发者工具/AI 编程基础设施

## 证据(README 行号)

> L3: Control your coding agents (Claude Code, Codex, Cursor, OpenCode, Devin, Grok, Hermes, Pi, Oh My Pi, Antigravity, Mu
> L17: No account or network connection is needed; sessions stay on your device. The desktop app is built on zgx (native R

## 星数曲线

```mermaid
xychart-beta
    title "zeronsh/zeron 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3714 --> 4031
    line [3740, 3759, 3766, 3771, 3774, 3786, 3796, 3831, 3850, 3856, 3863, 3873, 3888, 3907, 3915, 3918, 3933, 3945, 3952, 3958, 3972, 3983, 3986, 3992, 3994, 3999, 4005]
```

2026-11-25 3,740 → 2026-12-24 4,005（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `81fffbf43e3c` · [字段定义](../../DATASET.md)*
