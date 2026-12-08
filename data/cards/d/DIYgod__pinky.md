# DIYgod/pinky

⭐ 3,202 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 AI Agent 在你监督下操作 iPhone/Android 手机**

一个跨平台桌面应用（macOS/Windows/Linux），通过 MCP 让 Claude Code、Codex、Cursor 等任意 Agent 操作真实手机，用户可在电脑端查看屏幕、批准付款/发送等风险步骤、随时接管并导出操作记录；批准规则由 Pinky 网关强制执行而非依赖提示词。手机端 App 可脱离电脑独立执行任务，支持 DeepSeek、Qwen、Kimi、GLM、Claude、GPT、Gemini 及 Ollama/LM Studio 本地模型。支持 Android 10-17 与 iOS 16+，当前状态为 pre-alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 接入任意 Agent 操作真实手机，网关强制审批风险步骤
- 手机端 App 可选多模型独立执行任务，无需电脑
- 银行/钱包/密码管理应用对 Agent 默认不可见，PIN 永不暴露给 Agent
- 每步操作留存文字、截图与录屏，可导出 HTML 报告

## 适用场景

- 让 Claude Code 等 Agent 代你在手机上完成操作，同时保留审批权
- 在手机上直接用语音或文字让 AI 执行任务
- 定时执行手机任务或在条件满足时收到通知

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Let AI use your iPhone or Android phone, with you in the loop: any agent from macOS, Windows or Linux, or Pinky its
> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L12: - **Pinky on the phone, no computer needed.** Pinky's app on Android and iPhone does tasks by itself with a model y

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 23 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1966 --> 3314
    line [2078, 2139, 2208, 2287, 2373, 2458, 2535, 2585, 2637, 2675, 2717, 2782, 2809, 2837, 2867, 2887, 2921, 2961, 3003, 3028, 3071, 3202, 3202]
```

2026-11-13 2,078 → 2026-12-08 3,202（+1,124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `a3242ea89e01` · [字段定义](../../DATASET.md)*
