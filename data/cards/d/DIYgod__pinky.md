# DIYgod/pinky

⭐ 3,481 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 AI agent 经 MCP 操作你的 iPhone/Android 手机，人负责审批**

Pinky 是一个跨平台桌面应用（macOS/Windows/Linux），通过 MCP 协议让 Claude Code、Claude Desktop、Codex、Cursor 或任意支持 MCP 的 agent 操作真实的 iPhone 或 Android 手机；手机画面镜像到电脑，风险步骤（支付、发送、删除等）由 Pinky 网关强制拦截并等待用户批准，agent 无法自行通过。手机端 Pinky 应用可不接电脑独立执行任务，支持自行选择模型。提供操作记录、截图与屏幕录制导出。当前为 pre-alpha 状态。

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

- 经 MCP 接入任意 agent（Claude Code、Codex、Cursor 等）操作真实手机
- 风险步骤审批由网关强制执行，agent 无法自我批准
- Android 13+ 支持隐藏第二屏幕，手机主屏可继续自用
- 手机端应用可独立运行任务，模型可选（DeepSeek/Qwen/Kimi/GLM/Claude/GPT/Gemini/Ollama/LM Studio）

## 适用场景

- 让电脑上的编码 agent 代为操作手机完成多步任务
- 支付、发送消息等敏感操作前强制人工确认
- 定时任务与条件触发的手机自动化
- 记录每步操作并导出 HTML 报告以便复查

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any
> L15: - **Free and open source** under the Apache-2.0 license, with no account to create.

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2263 --> 3591
    line [2373, 2458, 2535, 2585, 2637, 2675, 2717, 2782, 2809, 2837, 2867, 2887, 2921, 2961, 3003, 3028, 3071, 3202, 3253, 3326, 3356, 3380, 3392, 3425, 3459, 3481]
```

2026-11-18 2,373 → 2026-12-17 3,481（+1,108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `93f1fbd68791` · [字段定义](../../DATASET.md)*
