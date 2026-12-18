# DIYgod/pinky

⭐ 3,531 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 MCP agent 经人工审批操作 iPhone/Android 手机**

Pinky 通过 MCP 协议让 Claude Code、Claude Desktop、Codex、Cursor 等任意 agent 操作真实的 iPhone 或 Android 手机：用户在电脑端查看屏幕、审批支付/发送等风险步骤、随时接管并回看记录。审批规则由 Pinky 网关强制执行，agent 无法自行放行；银行/钱包类应用默认不可见。手机端应用可脱离电脑独立执行任务，支持 DeepSeek、Qwen、Kimi、GLM、Claude、GPT、Gemini 及 Ollama/LM Studio 本地模型。提供 macOS/Windows/Linux 安装包，状态为 pre-alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 审批在网关层强制执行，agent 无法自我放行
- 支持任意可接 MCP 的 agent，stdio 或 HTTP 连接
- 手机端应用无需电脑可独立运行，模型可自选
- 每步生成截图与录屏，可导出 HTML 报告

## 适用场景

- 让 Claude Code 等 agent 代操作手机完成任务
- 自动执行需人工确认的支付、发消息等手机操作
- 在隐藏第二屏上运行 agent 同时自己继续用手机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any
> L12: - **Pinky on the phone, no computer needed.** Pinky's app on Android and iPhone does tasks by itself with a model y

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2353 --> 3614
    line [2458, 2535, 2585, 2637, 2675, 2717, 2782, 2809, 2837, 2867, 2887, 2921, 2961, 3003, 3028, 3071, 3202, 3253, 3326, 3356, 3380, 3392, 3425, 3459, 3481, 3509]
```

2026-11-19 2,458 → 2026-12-18 3,509（+1,051）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ff46493650a3` · [字段定义](../../DATASET.md)*
