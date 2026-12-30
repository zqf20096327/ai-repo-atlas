# enieuwy/showy-quota

⭐ 28 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/enieuwy/showy-quota) · 个人维护

**在 SketchyBar/tmux/Zellij 常驻显示 AI 订阅配额用量**

由 CodexBar 驱动的状态条插件集合，从 CodexBar 的 /health 与 /usage 接口读取各 AI 订阅的配额与窗口数据，渲染为 SketchyBar 行/环形、tmux 状态栏、Zellij WASM 插件、Waybar/Polybar 模块及 CLI statusline 等多种形态；自身不做认证与解析，凭证与配额解析完全依赖 CodexBar。提供 pacing 标记、good/warn/bad 阈值着色、多主题与诊断命令（--diagnose 支持 JSON 与脱敏）。发布物为预编译二进制与 shell 脚本，安装无需 Rust 工具链。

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

- 支持 SketchyBar、tmux、Zellij、Waybar、Polybar、CLI statusline 六类展示面
- 零认证配置：凭证与解析全部依赖 CodexBar
- 阈值着色与 pacing 标记，内置 Catppuccin/Nord/Dracula 等主题
- --diagnose 输出 JSON 诊断并支持 --redact 脱敏

## 适用场景

- 在 macOS 菜单栏常驻查看 Claude/Codex 等订阅配额余量
- 在 tmux/Zellij 终端条中显示 AI 用量进度
- 用 hook/cron 脚本读取配额数据做自动化提醒

## 场景标签

 · 领域:开发者工具/状态栏监控

## 证据(README 行号)

> L3: Always-on AI plan quota strips for **SketchyBar**, **Zellij**, and **tmux**,
> L13: codexbar serve → http://127.0.0.1:8080/health + /usage
> L20: - **Zero auth/config:** Relies entirely on CodexBar for credentials and parsing.

## 星数曲线

```mermaid
xychart-beta
    title "enieuwy/showy-quota 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-14", "2026-12-30"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-01 27 → 2026-12-30 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `073e2acb3ffc` · [字段定义](../../DATASET.md)*
