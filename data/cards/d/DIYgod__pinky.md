# DIYgod/pinky

⭐ 3,741 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 AI Agent 通过 MCP 操作 iPhone/Android 手机，人审批关键步骤**

Pinky 是一个桌面应用（macOS/Windows/Linux），把任意支持 MCP 的 Agent（Claude Code、Codex、Cursor 等）接入真实手机：在电脑上镜像屏幕、由网关强制执行审批规则，付款/发送/删除等步骤需用户点击放行，Agent 无法自我批准。支持 Android 13+ 隐藏副屏运行、随时接管、每步生成截图与录屏报告，手机端 App 也可选模型独立执行任务。当前状态为 pre-alpha。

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

- 审批规则在 Pinky 网关执行，Agent 无法自行通过
- 支持 Android 10–17 与 iOS 16+，手机端 App 可脱离电脑独立运行
- Android 13+ 上 Agent 在隐藏副屏工作，主屏可继续使用
- 每次运行生成文字步骤、截图与录屏的 HTML 报告

## 适用场景

- 让 Claude Code 在手机上代发消息，发送前我点击确认
-  payments/删除等风险操作设为需审批后交 Agent 跑任务
- 手机不在身边时用电脑解锁并操作它

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any
> L26: **Status:** pre-alpha. Claude Code has used real phones through it end to end (an Android phone over USB, an iPhone

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2884 --> 3812
    line [2961, 3003, 3028, 3071, 3202, 3253, 3326, 3356, 3380, 3392, 3425, 3459, 3481, 3509, 3531, 3542, 3563, 3578, 3589, 3604, 3629, 3651, 3660, 3674, 3727, 3735, 3735]
```

2026-12-03 2,961 → 2027-01-02 3,735（+774）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `afa9b73e759a` · [字段定义](../../DATASET.md)*
