# paperfoot/xmaster-cli

⭐ 13 · Rust · MIT · 推送 2026-11-01 · [GitHub](https://github.com/paperfoot/xmaster-cli) · 个人维护

**让 AI agent 通过浏览器会话读写 X (Twitter) 的 CLI 工具**

单个 Rust 二进制的 X 命令行工具：通过用户已登录的浏览器会话执行读取（帖子、线程、搜索、时间线）与写入（发帖、回复、点赞、关注），日常命令不走付费 X API。面向运行 Claude Code、Codex、Gemini 的用户与需要在 shell 中操作 X 的开发者。为 agent 提供 JSON 输出、结构化错误、退出码与约 7 KB 的 agent-info 清单；支持 --dry-run 草稿检查、每日限额与动作间隔限速，并提供只读环境变量护栏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过浏览器会话执行读写，日常读取与发帖免费
- 管道输出 JSON、统一错误格式含 retryable 字段、5 类退出码
- skill install 命令为 Claude Code/Codex/Gemini CLI 安装技能
- XMASTER_READ_ONLY 等环境变量为无人值守 agent 提供护栏

## 适用场景

- 让 AI agent 用自然语言读推文并回复任意线程
- 在 shell 中以 JSON 形式读取和检索 X 内容
- 避开 X API 按条计费执行日常点赞关注等操作

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Let your AI agent use X the way you do: read anything, reply to any thread, post, like and follow through your own
> L15: For people who run Claude Code, Codex or Gemini on their X account, and for developers who want X in the shell with
> L42: - **Made for agents.** Compact JSON when piped, one error format with `retryable` and `retry_after_secs`, exit code

## 星数曲线

```mermaid
xychart-beta
    title "paperfoot/xmaster-cli 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `39ace8eac862` · [字段定义](../../DATASET.md)*
