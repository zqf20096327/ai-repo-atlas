# DIYgod/pinky

⭐ 3,674 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 AI agent 在你监督下操作 iPhone/Android 手机的 MCP 网关应用**

桌面应用（macOS/Windows/Linux）通过 MCP 协议让 Claude Code、Codex、Cursor 等任意 agent 操作真实手机：屏幕镜像、审批支付/删除/发送等敏感步骤、随时接管并生成步骤级记录报告。审批规则由 Pinky 网关强制执行而非 agent 提示词约束。手机端应用可脱离电脑独立执行任务，支持 DeepSeek/Qwen/Claude 等模型或 Ollama 本地模型。当前为 pre-alpha 状态，数据保留在本机。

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

- MCP 网关强制审批：支付/删除/发送等步骤由网关拦截，agent 无法自行批准
- Android 13+ 提供隐藏第二屏幕，agent 操作不影响本人使用手机
- 每步含文字描述、截图与标记录屏，可导出 HTML 报告
- 自带 adb，无需额外安装 Android 工具

## 适用场景

- 让 Claude Code 等 agent 代为操作手机完成批量任务
- 对支付、转账等敏感操作逐一人工审批
- 手机上直接用自带应用执行语音输入的任务
- 定时执行手机任务并记录全程操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any
> L17:  You decide what waits: Pinky You approve the risky steps. Payments, trades and transfers wait for your click; in S

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2787 --> 3754
    line [2867, 2887, 2921, 2961, 3003, 3028, 3071, 3202, 3253, 3326, 3356, 3380, 3392, 3425, 3459, 3481, 3509, 3531, 3542, 3563, 3578, 3589, 3604, 3629, 3651, 3660, 3674]
```

2026-11-29 2,867 → 2026-12-28 3,674（+807）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2863a666375a` · [字段定义](../../DATASET.md)*
