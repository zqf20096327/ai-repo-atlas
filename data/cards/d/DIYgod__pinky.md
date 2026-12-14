# DIYgod/pinky

⭐ 3,425 · Go · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 AI agent 经人在回路操控 iPhone/Android 手机的 MCP 工具**

Pinky 是一个让 MCP agent（Claude Code、Claude Desktop、Codex、Cursor 等）操作真实 iPhone 或 Android 手机的桌面应用，覆盖 macOS、Windows 与 Linux。审批规则运行在其网关层而非 agent 指令中，支持逐步人工批准、随时接管、隐藏第二屏幕（Android 13+）与全操作记录导出。手机端 App 可脱离电脑自主执行任务。状态为 pre-alpha，Apache-2.0 许可，通过发布页下载安装包。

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

- 经 MCP 接入任意 agent，控制真实 iOS 16+/Android 10-17 手机
- 审批规则由网关强制执行，agent 无法自行批准，敏感操作默认等待确认
- Android 13+ 提供隐藏第二屏幕，操作记录含截图与录屏并导出 HTML 报告
- 手机端 App 可选 DeepSeek/Qwen/Kimi/GLM/Claude/GPT/Gemini 或本地 Ollama/LM Studio 模型

## 适用场景

- 让 Claude Code 等agent 代为操作手机完成消息、应用等任务
- 支付、转账等敏感步骤需人工点击批准的场景
- 在无电脑的手机端直接下达并运行任务
- 定时执行手机任务并在条件满足时通知

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2090 --> 3510
    line [2208, 2287, 2373, 2458, 2535, 2585, 2637, 2675, 2717, 2782, 2809, 2837, 2867, 2887, 2921, 2961, 3003, 3028, 3071, 3202, 3253, 3326, 3356, 3380, 3392]
```

2026-11-15 2,208 → 2026-12-14 3,392（+1,184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `e353069227f2` · [字段定义](../../DATASET.md)*
