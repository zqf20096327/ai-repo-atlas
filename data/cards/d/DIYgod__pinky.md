# DIYgod/pinky

⭐ 3,604 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 AI 代理在人工审批下操作 iPhone/Android 手机**

Pinky 是一个跨 macOS/Windows/Linux 的桌面应用，通过 MCP 协议让任意 AI 代理（Claude Code、Codex、Cursor 等）操作真实手机，同时用户在电脑上观看、批准高风险步骤、随时接管并查看带截图与录屏的操作记录。审批规则运行在 Pinky 自身的网关中，代理无法自行批准；银行/钱包类应用默认对代理不可见。手机端应用也可脱离电脑独立执行任务，模型可选 DeepSeek、Qwen、Kimi、Claude、Ollama 本地模型等。当前为 pre-alpha 状态。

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

- MCP 网关强制审批：支付、发消息、删除等步骤等待用户点击，代理无法自我批准
- 支持 Android 10-17 与 iOS 16+，Windows/Linux/macOS 三平台原生应用（无 Electron）
- 手机端应用可脱离电脑独立运行任务，模型可选云端或 Ollama/LM Studio 本地
- 每步操作留存文字、截图与录屏，可导出 HTML 报告

## 适用场景

- 让 Claude Code 等代理在手机上执行任务，我逐步审批放行
- 手机端定时任务或条件触发的自动化，完成后留档可查
- 锁着的手机从电脑端用 Touch ID 确认远程解锁

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2629 --> 3692
    line [2717, 2782, 2809, 2837, 2867, 2887, 2921, 2961, 3003, 3028, 3071, 3202, 3253, 3326, 3356, 3380, 3392, 3425, 3459, 3481, 3509, 3531, 3542, 3563, 3578, 3589, 3604]
```

2026-11-25 2,717 → 2026-12-24 3,604（+887）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c86f19f35b69` · [字段定义](../../DATASET.md)*
