# DIYgod/pinky

⭐ 3,589 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 MCP agent 受控操作 iPhone/Android 手机的人工把关网关**

Pinky 是一个跨平台桌面应用（另有手机端 App）：通过 MCP 让 Claude Code、Codex、Cursor 等任意 agent 操作真实的 iPhone 或 Android 手机，用户可在电脑端观看镜像、审批风险步骤、随时接管并回看逐步记录（文字、截图、带标注录屏，可导出 HTML 报告）。关键机制是其网关强制执行审批规则：支付、发送、删除等操作等待用户点击，agent 无法自行批准；银行/钱包应用默认对 agent 隐藏。当前状态为 pre-alpha。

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

- 网关侧强制审批规则，agent 无法自我批准
- Android 13+ 支持 agent 在隐藏第二屏幕上工作
- 每个任务生成含截图与录屏的 HTML 报告，数据留在本机
- 手机端 App 可独立运行任务，模型可选 DeepSeek/Qwen/Kimi/GLM/Claude/GPT/Gemini 或 Ollama/LM Studio 本地模型

## 适用场景

- 让 Claude Code 等编排 agent 代我在手机上执行任务，同时保留审批控制权
- 把手机操作委托给定时任务或条件触发的自动化
- 在银行/支付等敏感操作上要求人工确认

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any
> L42: |**Agent**|Any agent that can use MCP servers, such as Claude Code, Claude Desktop, Codex or Cursor|

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2584 --> 3680
    line [2675, 2717, 2782, 2809, 2837, 2867, 2887, 2921, 2961, 3003, 3028, 3071, 3202, 3253, 3326, 3356, 3380, 3392, 3425, 3459, 3481, 3509, 3531, 3542, 3563, 3578, 3589]
```

2026-11-24 2,675 → 2026-12-23 3,589（+914）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d9ef7c2be807` · [字段定义](../../DATASET.md)*
