# DIYgod/pinky

⭐ 3,071 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**在人工审批把关下，让 AI 操作你的 iPhone 或 Android 手机**

Pinky 是一款跨 macOS/Windows/Linux 的桌面应用，通过 MCP 协议让 Claude Code、Codex、Cursor 等任意 agent 操作真实的 iPhone 或 Android 手机：用户在电脑端观看屏幕镜像、审批付款等风险步骤、随时接管并查看带截图与录屏的操作记录。审批规则由 Pinky 网关强制执行，agent 无法自行绕过；银行/钱包类应用默认对 agent 隐藏。手机端 app 也可独立运行任务，支持 DeepSeek、Qwen、Kimi、Claude、Ollama 等多种模型。状态为 pre-alpha。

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

- 通过 MCP 接入任意 agent 操作真实 iPhone/Android 手机
- 风险步骤由网关强制人工审批，含敏感应用隐藏与密码字段禁输
- 手机端 app 可无电脑独立运行任务，模型自选（DeepSeek/Qwen/Kimi/GLM/Claude/GPT/Ollama 等）
- 每步操作留有文字、截图与录屏记录，可导出 HTML 报告

## 适用场景

- 让 Claude Code 等 agent 代为操作手机上的应用
- 自动执行需要人工确认付款/发送的手机任务
- 在电脑上远程查看并接管手机上的 AI 操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any
> L26: **Status:** pre-alpha. Claude Code has used real phones through it end to end (an Android phone over USB, an iPhone

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 21 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1979 --> 3170
    line [2078, 2139, 2208, 2287, 2373, 2458, 2535, 2585, 2637, 2675, 2717, 2782, 2809, 2837, 2867, 2887, 2921, 2961, 3003, 3028, 3071]
```

2026-11-13 2,078 → 2026-12-06 3,071（+993）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `3c1041cb6189` · [字段定义](../../DATASET.md)*
