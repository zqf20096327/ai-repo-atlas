# enieuwy/showy-quota

⭐ 28 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/enieuwy/showy-quota) · 个人维护

**为 macOS/Linux 状态栏显示 AI 套餐配额用量的条带工具**

由 CodexBar 驱动的常驻配额条带，在 SketchyBar、tmux、Zellij（含 WASM 插件）、Waybar、Polybar 及 Agent CLI statusline 等多种界面上渲染 AI 套餐用量；提供按剩余额度与时间阈值的配色、节奏标记、多主题（Catppuccin/Nord 等）与可选 ring 模式。认证与解析完全依赖 CodexBar，自身零配置；发布 tarball 含预编译二进制，无需 Rust/Cargo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 SketchyBar/tmux/Zellij/Waybar/Polybar 等多种状态栏 surface
- 零认证零配置，凭据与解析全部由 CodexBar 承担
- 多主题与 dual/mono3/mono4/dual2 终端渲染模式
- 供应商故障时图标变色并点击跳转官方状态页

## 适用场景

- 在菜单栏或终端多路复用器中常驻查看 AI 套餐剩余额度
- 多家 AI 服务用量到期与重置时间的集中提示
- 定制个人状态栏（ricing）主题与配色

## 场景标签

 · 领域:开发工具/状态栏监控

## 证据(README 行号)

> L3: Always-on AI plan quota strips for **SketchyBar**, **Zellij**, and **tmux**,
> L20: - **Zero auth/config:** Relies entirely on CodexBar for credentials and parsing.
> L43: 1. **Install and enable CodexBar.** It is the only thing that talks to providers.

## 星数曲线

```mermaid
xychart-beta
    title "enieuwy/showy-quota 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-14", "2027-01-02"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-04 27 → 2027-01-02 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1250d966dffa` · [字段定义](../../DATASET.md)*
