# aaditya-v-more/claude-graft

⭐ 127 · Swift · MIT · 推送 2026-12-03 · [GitHub](https://github.com/aaditya-v-more/claude-graft) · [官网](https://graft.aadityamore.com/) · 个人维护

**多开 Claude Desktop 账号的菜单栏工具，额度用尽自动接力**

面向 Mac 和 Windows 的桌面工具：为每个 Claude 账号启动一个独立的 Claude Desktop 实例并保持登录，按用户设定的顺序共享额度——某账号到达五小时或周限额时，同一会话由下一账号继续回答。还提供菜单栏用量显示、五小时窗口自动衔接、Claude Code CLI 复用同一批账号、系统级听写入口及各账号 artifacts/projects/chats 的聚合列表。安装依赖已有 Claude Desktop；共享额度功能要求 macOS 15，自动衔接、听写与 CLI 功能目前仅限 Mac。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个账号独立 Claude Desktop 实例，一次登录长期保持
- 额度接力：同一会话在账号限额时切换到下一账号，聊天与文件位置不变
- Claude Code CLI 可复用同一批账号，菜单栏列出近期会话及所用账号
- 菜单栏/任务栏显示各账号五小时与周用量，支持定时自动衔接

## 适用场景

- 同时管理多个 Claude 账号并排使用 Claude Desktop
- 长会话中某账号限额后不中断地继续对话
- 在终端或编辑器里让 Claude Code 轮流使用多个账号的额度

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L21: Every Claude account gets its own Claude Desktop, all open at once and each
> L48: **Shared usage.** As an account nears its limit, Claude Code carries on with the
> L77: Graft borrows each Claude's login rather than copying it, and its tokens go to

## 星数曲线

```mermaid
xychart-beta
    title "aaditya-v-more/claude-graft 星数(近 24 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 55 --> 133
    line [64, 61, 68, 71, 73, 74, 76, 77, 79, 92, 95, 96, 97, 98, 101, 106, 109, 110, 112, 116, 118, 122, 123, 127]
```

2026-11-02 64 → 2026-12-05 127（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `eec69cb3a075` · [字段定义](../../DATASET.md)*
