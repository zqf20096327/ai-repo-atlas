# enieuwy/showy-quota

⭐ 28 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/enieuwy/showy-quota) · 个人维护

**在状态栏实时显示 AI 订阅配额用量的状态条组件**

面向 macOS/Linux 桌面与终端用户的状态条插件集合，从 CodexBar 读取各 AI 服务商的配额用量数据，在 SketchyBar、tmux、Zellij、Waybar、Polybar 等界面渲染为常驻配额条。自身不做认证与数据获取，完全依赖 CodexBar 提供凭据与解析；支持主题（Catppuccin、Nord 等）、阈值配色、按模型族的环形模式，以及双行/六分体/八分体等终端渲染模式。提供 release 预编译包与源码安装，支持 shell 补全与 JSON 诊断输出。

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

- 覆盖 SketchyBar/tmux/Zellij/Waybar/Polybar/Agent CLI statusline 六类界面
- 零认证配置，凭据与解析全部由 CodexBar 承担
- 支持按剩余配额与时间阈值 good/warn/bad 配色及 pacing 标记
- 多种终端渲染模式（dual/dual2/mono3/mono4）可按服务商自动选择

## 适用场景

- 在菜单栏随时查看 Claude/Gemini 等订阅计划的剩余配额
- 在 tmux/Zellij 状态栏里跟踪 AI 用量消耗节奏
- 服务商故障时通过状态条图标颜色快速发现并跳转官方状态页

## 场景标签

 · 领域:开发者工具/状态栏组件

## 证据(README 行号)

> L3: Always-on AI plan quota strips for **SketchyBar**, **Zellij**, and **tmux**,
> L20: - **Zero auth/config:** Relies entirely on CodexBar for credentials and parsing.
> L43: 1. **Install and enable CodexBar.** It is the only thing that talks to providers.

## 星数曲线

```mermaid
xychart-beta
    title "enieuwy/showy-quota 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-14", "2026-12-19"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-20 27 → 2026-12-19 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `862609e0d0cf` · [字段定义](../../DATASET.md)*
