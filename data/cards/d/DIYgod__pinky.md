# DIYgod/pinky

⭐ 3,735 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 AI agent 在你审批下操作 iPhone/Android 手机**

Pinky 通过 MCP 协议把真实手机暴露给任意 agent（Claude Code、Claude Desktop、Codex、Cursor 等）：用户在电脑端观看手机镜像、批准付款等风险步骤、随时接管并查看带截图与录屏的运行记录。审批规则在 Pinky 网关层强制执行，agent 无法自我批准。手机端 App 可脱离电脑独立执行任务，模型可选 DeepSeek、Qwen、Kimi、GLM、Claude、GPT、Gemini 或 Ollama/LM Studio 本地模型。桌面端为原生应用，支持 macOS/Windows/Linux，自带 adb。当前为 pre-alpha 状态。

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

- MCP 网关层强制审批：付款、发送、删除等步骤由用户点击放行，agent 不能自我批准
- 支持 Android 10–17 与 iOS 16+，电脑端覆盖 macOS/Windows/Linux
- 手机端 App 可选 DeepSeek/Qwen/Kimi/GLM/Claude/GPT/Gemini 及 Ollama、LM Studio 本地模型独立运行
- 每步任务的文字记录、截图与录屏可导出 HTML 报告，数据留在本机

## 适用场景

- 让 agent 代我在手机上完成下单、发消息等操作，风险步骤由我逐个批准
- 在手机端直接下达语音或文字任务，无需电脑
- 定时执行手机任务或在满足条件时收到通知

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any
> L12: - **Pinky on the phone, no computer needed.** Pinky's app on Android and iPhone does tasks by itself with a model y

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2840 --> 3816
    line [2921, 2961, 3003, 3028, 3071, 3202, 3253, 3326, 3356, 3380, 3392, 3425, 3459, 3481, 3509, 3531, 3542, 3563, 3578, 3589, 3604, 3629, 3651, 3660, 3674, 3727, 3735]
```

2026-12-02 2,921 → 2027-01-01 3,735（+814）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c79d31e1f2d3` · [字段定义](../../DATASET.md)*
