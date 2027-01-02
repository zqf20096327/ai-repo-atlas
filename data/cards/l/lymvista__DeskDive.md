# lymvista/DeskDive

⭐ 7,457 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/lymvista/DeskDive) · [官网](https://deskdive.dev/) · 组织维护 · 中文 README

**给编码 agent 提供桌面屏幕捕获与输入控制的开源 Rust 工具**

以单个 Rust 原生二进制（官方发布包 14.8–19.5 MiB）形式提供桌面捕获、输入注入与 HUD 能力，支持 Linux（X11/Wayland）、macOS、Windows。通过 stdio MCP 向 Claude Code、Codex、Cursor 等 6 类编码 agent 暴露 6 个工具，也可反向启动 14 种已安装的 agent CLI，或经 Ollama 等本地模型运行。安全机制包括物理输入触发暂停、本地 Confirm 门（MCP 工具不可批准）与 Standard/Reduced/Unattended/Guide/Watch 五种模式。Wayland 当前仅支持捕获，macOS 未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- stdio MCP 接入 6 类编码 agent，6 个工具与 workflow_v1（最多 12 步）
- 物理输入移动即暂停自动化并立即释放按住的按键
- 高风险动作经本地 HUD Confirm 门，MCP 工具无法点击或绕过
- 单二进制 ≤25 MiB，默认无 GPU、离线自检

## 适用场景

- 让编码 agent 查看屏幕上的浏览器或应用并据此修改代码
- 让 agent 走查本地应用的设置与导出流程并报告问题
- 用 Guide 模式在屏幕上标注目标而不注入任何输入
- 通过 Ollama 在本地离线运行桌面自动化并设零成本上限

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  Native Rust open-source alternative to OpenAI Skydive. Give any AI model or coding agent desktop eyes and hands in 
> L23: - **Built for your coding agent and any model.** Connect `Claude Code`, `Codex`, `OpenCode`, `Cursor`, `Antigravity
> L88: 1. **Give your coding agent desktop tools over MCP**: `deskdive connect claude-code` (also `codex`, `opencode`, `cu

## 星数曲线

```mermaid
xychart-beta
    title "lymvista/DeskDive 星数(近 16 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 8188
    line [140, 2104, 3115, 3893, 4400, 4955, 5363, 5806, 6099, 6339, 6503, 6661, 7066, 7271, 7457, 7457]
```

2026-12-17 140 → 2027-01-02 7,457（+7,317）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5cfab37ee16a` · [字段定义](../../DATASET.md)*
