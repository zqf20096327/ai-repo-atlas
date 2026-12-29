# Rfluid/aura

⭐ 18 · Rust · 推送 2026-12-14 · [GitHub](https://github.com/Rfluid/aura) · 个人维护

**系统托盘内的 AI Agent 用量报告器：实时显示 token 与配额**

Rust 编写的系统托盘指示器，读取 AI Agent（Claude Code、Codex、Gemini、Antigravity）的 token 消耗、订阅配额窗口与估算成本，以图标环形进度、悬停提示与弹窗（Quota/Forecast/Summary/Models 标签页）呈现，并支持插件系统扩展自定义指标面板。提供 headless CLI 子命令（usage/quota/state/completions）供脚本调用，配置经单个 TOML 文件管理并支持热重载，快捷键与主题均可自定义。安装器默认设置开机自启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托盘图标环形显示会话进度、颜色按周配额分档（黄/橙/红）
- 多 Agent 配置文件切换，选择跨会话持久化
- 插件系统以独立可执行文件发布 JSON 面板，支持自动发现
- CLI 读命令统一支持 --format text|json

## 适用场景

- 在系统托盘实时监控订阅配额，避免超限
- 按模型查看 token 消耗分布
- 用 CLI 脚本导出周期性用量快照

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L10: Aura is a lightweight Rust **system-tray indicator** — sits next to wifi
> L68: - **Multi-agent support** — Claude Code, Codex, Gemini, and Antigravity out of the box; custom command agents on th
> L110: Running `aura` with no arguments launches the tray; subcommands run

## 星数曲线

```mermaid
xychart-beta
    title "Rfluid/aura 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-30 18 → 2026-12-29 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e64c4d1b675e` · [字段定义](../../DATASET.md)*
