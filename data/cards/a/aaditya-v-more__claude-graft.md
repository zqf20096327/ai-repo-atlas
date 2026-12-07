# aaditya-v-more/claude-graft

⭐ 127 · Swift · MIT · 推送 2026-12-03 · [GitHub](https://github.com/aaditya-v-more/claude-graft) · [官网](https://graft.aadityamore.com/) · 个人维护

**多账户并行运行 Claude Desktop 并共享用量的 Mac/Windows 工具**

让每个 Claude 账户各有一个常驻登录的 Claude Desktop 实例同时运行；当某账户触及五小时或每周限额时，Claude Code 依顺序切换到下一账户继续同一对话，聊天与文件位置不变。菜单栏展示各账户用量与token统计（按 Anthropic API 价格折算），支持自动开启下一个五小时窗口、跨账户访问 Artifacts/projects，并可在 Mac 任意应用中调用 Claude Desktop 的听写功能。要求先安装 Claude Desktop；共享用量在 Mac 上需 macOS 15。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每账户独立 Claude Desktop 实例，登录持久保持
- 限额后 Claude Code 自动切换账户延续同一对话
- 菜单栏展示各账户五小时/每周用量与按账户/模型/日的 token 统计
- 自动开启下一五小时窗口；Mac 全局调用 Claude 听写

## 适用场景

- 管理多个 Claude 账户并行使用 Claude Desktop
- 编码时账户触及限额后不中断地继续 Claude Code 会话
- 按账户统计 Claude Code 的 token 消耗与折算成本
- 在任意 Mac 应用中使用 Claude 的听写输入

## 场景标签

 · 领域:开发者工具/LLM 客户端管理

## 证据(README 行号)

> L21: Every Claude account gets its own Claude Desktop, all open at once and each
> L22: signed in for good. When one hits its five-hour or weekly limit, Claude Code
> L48: **Shared usage.** As an account nears its limit, Claude Code carries on with the

## 星数曲线

```mermaid
xychart-beta
    title "aaditya-v-more/claude-graft 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 55 --> 133
    line [61, 68, 71, 73, 74, 76, 77, 79, 92, 95, 96, 97, 98, 101, 106, 109, 110, 112, 116, 118, 122, 123, 127, 127]
```

2026-11-07 61 → 2026-12-07 127（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6ef04c040dfb` · [字段定义](../../DATASET.md)*
