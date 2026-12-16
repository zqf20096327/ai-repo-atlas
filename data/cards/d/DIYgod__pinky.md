# DIYgod/pinky

⭐ 3,459 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 AI agent 经 MCP 操作你的 iPhone/Android 手机，人可审批**

跨平台桌面应用（macOS/Windows/Linux），通过 MCP 让 Claude Code、Codex、Cursor 等 agent 在真实手机上执行操作；风险步骤（支付、发送、删除等）由本地网关强制人工审批，agent 无法自行放行。支持屏幕镜像、随时接管、逐步记录并导出 HTML 报告；Android 13+ 可在隐藏副屏运行。手机端 app 可脱离电脑独立执行任务，模型可自选（DeepSeek/Qwen/Kimi/GLM/Claude/GPT/Gemini/Ollama/LM Studio）。当前为 pre-alpha 阶段。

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

- 网关强制审批：支付/发送/删除等步骤需人工确认，规则不依赖对 agent 的指令
- 支持任意能使用 MCP server 的 agent，stdio 或 HTTP 接入
- Android 隐藏副屏运行，操作记录含截图与带标记的屏幕录像
- 手机端 app 可自选模型独立执行任务

## 适用场景

- 让电脑上的 agent 在真实手机上完成操作，人工审批风险步骤
- 手机端直接下达语音或文字任务，无需电脑
- 回看每次任务的操作记录并导出报告

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L9: - **Every platform.** One app for macOS (Apple silicon and Intel), Windows and Linux. It drives Android phones (Andr
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2170 --> 3576
    line [2287, 2373, 2458, 2535, 2585, 2637, 2675, 2717, 2782, 2809, 2837, 2867, 2887, 2921, 2961, 3003, 3028, 3071, 3202, 3253, 3326, 3356, 3380, 3392, 3425, 3459]
```

2026-11-17 2,287 → 2026-12-16 3,459（+1,172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `897a54c21111` · [字段定义](../../DATASET.md)*
