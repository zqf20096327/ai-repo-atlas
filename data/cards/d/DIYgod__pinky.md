# DIYgod/pinky

⭐ 2,867 · Go · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 AI 代理在人工审批下操作 iPhone/Android 手机**

Pinky 是一个桌面应用（macOS/Windows/Linux）加手机端 App：通过 MCP 协议让 Claude Code、Codex、Cursor 等任意代理操作真实的 iPhone 或 Android 手机。关键机制是网关层强制执行审批——支付、删除、发送等操作等待用户点击确认，代理无法自行放行；银行/密码类应用默认不可见，并保留每步的截图、录屏与 HTML 报告。手机端 App 可脱离电脑独立用所选模型执行任务。当前为 pre-alpha 状态。Apache-2.0 许可。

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

- 网关层强制审批：支付/交易/发送等步骤等待用户确认，代理无法自我放行
- Android 13+ 支持隐藏第二屏幕，代理操作不占用手机主屏
- 每次运行留下分步文字、截图与录屏，可导出 HTML 报告
- 手机端 App 可自选模型（DeepSeek/Qwen/Kimi/GLM/Claude/GPT/Gemini/Ollama/LM Studio）独立执行任务

## 适用场景

- 让桌面上的编码代理在真机上代为操作手机 App
- 支付、转账等敏感操作前必须人工点击确认的场景
- 定时任务与条件触发的手机自动化
- 在手机上直接给 AI 下达任务，无需电脑

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 15 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 2000 --> 2945
    line [2078, 2139, 2208, 2287, 2373, 2458, 2535, 2585, 2637, 2675, 2717, 2782, 2809, 2837, 2867]
```

2026-11-13 2,078 → 2026-11-29 2,867（+789）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `56d947124484` · [字段定义](../../DATASET.md)*
