# aaditya-v-more/claude-graft

⭐ 145 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/aaditya-v-more/claude-graft) · [官网](https://graft.aadityamore.com/) · 个人维护

**多账户并行运行 Claude Desktop 并在限额间接力**

macOS/Windows 桌面工具，为每个 Claude 账户启动独立的 Claude Desktop 实例并保持登录；当某账户触达五小时或周限额时，在同一会话内切换到下一账户继续回答，仅答案更换、聊天与文件留在原处。支持为各账户设置每周用量目标、菜单栏用量展示、基于 Claude Code 转录的 token 统计与费用估算、自动开启新的五小时窗口，以及将 Claude Desktop 内置听写功能扩展到任意 Mac 应用。共享用量功能在 Mac 上要求 macOS 15；Auto-start、听写、CLI、Pi 与 Analytics 目前仅限 Mac。MIT 许可，macOS 通过 Homebrew cask 或 .dmg 安装，Windows 提供 Setup.exe。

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

- 每个账户独立 Claude Desktop 实例，一次登录长期保持
- 触达限额时同会话内自动切换到下一账户接力
- 菜单栏/任务栏展示各账户五小时与周用量
- 基于本地转录的 token 用量分析，按 Anthropic API 价格估算费用

## 适用场景

- 同时管理多个 Claude 账户并在限额间无缝切换
- 让终端里的 Claude Code 复用同一组账户额度
- 按账户/模型/日期统计本地 Claude Code 的 token 花费
- 在任意 Mac 应用中使用 Claude 的听写输入

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Run multiple Claude accounts side by side, on Mac and Windows.
> L21: Every Claude account gets its own Claude Desktop, all open at once and each
> L52: **Shared usage.** As an account nears its limit, Claude Code carries on with the

## 星数曲线

```mermaid
xychart-beta
    title "aaditya-v-more/claude-graft 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 97 --> 149
    line [101, 106, 109, 110, 112, 116, 118, 122, 123, 127, 130, 132, 133, 134, 135, 140, 142, 143, 145]
```

2026-11-24 101 → 2026-12-23 145（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `689fbb622f39` · [字段定义](../../DATASET.md)*
