# DIYgod/pinky

⭐ 3,380 · Go · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 MCP agent 在你确认下操作 iPhone/Android 手机**

Pinky 是一个桌面应用（另有手机端 app），通过 MCP 让任意 agent（如 Claude Code、Cursor 或任意脚本）操作真实的 iPhone 或 Android 手机；每一步经其网关执行，支付、发消息等风险操作默认需用户点击批准，agent 无法自行批准。支持手机投屏、随时接管、隐藏第二屏、电脑端解锁手机、定时任务与记忆，并逐步留痕（截图与录屏，可导出 HTML 报告）。手机端 app 可不接电脑独立运行任务，模型可选 DeepSeek、Qwen、Kimi、GLM、Claude、GPT、Gemini 及 Ollama/LM Studio 本地模型。当前为 pre-alpha 状态。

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

- 任意支持 MCP 的 agent 一键接入，网关强制执行批准规则
- 风险操作默认等待用户批准，银行/密码类应用对 agent 隐藏
- Android 13+ 上 agent 在隐藏第二屏工作，不占用手机主屏
- 每步操作生成截图与带标记录屏，可导出 HTML 报告

## 适用场景

- 让电脑上的编码 agent 代我在手机上完成操作并逐步确认
- 在手机上直接给 AI 下任务，无需连接电脑
- 定时执行手机任务或在条件满足时收到通知

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1951 --> 3483
    line [2078, 2139, 2208, 2287, 2373, 2458, 2535, 2585, 2637, 2675, 2717, 2782, 2809, 2837, 2867, 2887, 2921, 2961, 3003, 3028, 3071, 3202, 3253, 3326, 3356]
```

2026-11-13 2,078 → 2026-12-12 3,356（+1,278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `6278d01f7697` · [字段定义](../../DATASET.md)*
