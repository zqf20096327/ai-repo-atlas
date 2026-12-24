# aaditya-v-more/claude-graft

⭐ 145 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aaditya-v-more/claude-graft) · [官网](https://graft.aadityamore.com/) · 个人维护

**多 Claude 账户并行管理器：账户额度耗尽时接力续用**

面向 Claude Desktop/Claude Code 用户的桌面工具（Mac/Windows）：为每个 Claude 账户建立独立独立的 Claude Desktop 配置并行运行，当一个账户触及五小时或每周限额时，Claude Code 按预设顺序切换到其他账户继续同一对话。提供共享用量百分比目标、菜单栏用量显示、按账户/模型/日的 token 统计、自动开启新时段窗口，并支持 Claude Code CLI 与 Pi 编码代理接入同一账户池。共享用量功能需 macOS 15。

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

- 每账户独立 Claude Desktop 实例，保持登录状态
- 限额触顶时对话按顺序迁移到下一账户
- 菜单栏显示各账户五小时/每周用量
- 从 Claude Code transcripts 本地计算 token 用量与 API 价格成本，不外发数据

## 适用场景

- 同时管理多个 Claude 账户并在限额时无缝接力
- 让 Claude Code CLI 复用多个账户的额度
- 统计本地 Claude Code 的 token 消耗与折算成本

## 场景标签

 · 领域:开发者工具/LLM 客户端管理

## 证据(README 行号)

> L6:  Run multiple Claude accounts side by side, on Mac and Windows.
> L22: signed in for good. When one hits its five-hour or weekly limit, Claude Code
> L81: **Claude Code CLI too.** Claude Code run from a terminal, an editor or an app

## 星数曲线

```mermaid
xychart-beta
    title "aaditya-v-more/claude-graft 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 103 --> 148
    line [106, 109, 110, 112, 116, 118, 122, 123, 127, 130, 132, 133, 134, 135, 140, 142, 143, 145, 145]
```

2026-11-25 106 → 2026-12-24 145（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `abfc6d79dca7` · [字段定义](../../DATASET.md)*
