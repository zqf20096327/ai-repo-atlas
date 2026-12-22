# DIYgod/pinky

⭐ 3,578 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让人监督下用 AI Agent 操作 iPhone/Android 手机**

Pinky 是一款桌面应用（macOS/Windows/Linux），通过 MCP 让 Claude Code、Codex、Cursor 等任意 Agent 操作真实手机，用户可在电脑上观看、批准风险步骤（支付/发送/删除等）、随时接管并查看每步的文字与录屏记录；批准规则由网关强制执行。手机端 App 也可独立以用户选择的模型执行任务，支持定时任务、隐藏第二屏幕与电脑端解锁手机。状态为 pre-alpha，Apache-2.0 许可。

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

- 通过 MCP 接入任意 Agent（Claude Code/Codex/Cursor 等），网关强制执行审批规则
- 手机端 App 可无电脑独立执行任务，可选 DeepSeek/Qwen/Kimi/GLM/Ollama 等模型
- Android 13+ 支持隐藏第二屏幕，Agent 操作不占用手机主屏
- 每步生成文字记录与带标记的录屏，可导出 HTML 报告

## 适用场景

- 让 Agent 代我在手机上执行应用内操作，风险步骤由我点击批准
- 手机不在身边时通过电脑远程完成手机上的任务
- 给 Agent 设定支付/删除等敏感操作的拦截范围
- 定时让 AI 在手机上执行例行任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L12: - **Pinky on the phone, no computer needed.** Pinky's app on Android and iPhone does tasks by itself with a model y
> L42: |**Agent**|Any agent that can use MCP servers, such as Claude Code, Claude Desktop, Codex or Cursor|

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2585 --> 3668
    line [2675, 2717, 2782, 2809, 2837, 2867, 2887, 2921, 2961, 3003, 3028, 3071, 3202, 3253, 3326, 3356, 3380, 3392, 3425, 3459, 3481, 3509, 3531, 3542, 3563, 3578]
```

2026-11-23 2,675 → 2026-12-22 3,578（+903）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `748ded27edbe` · [字段定义](../../DATASET.md)*
