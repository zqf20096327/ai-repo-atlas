# aaditya-v-more/claude-graft

⭐ 145 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aaditya-v-more/claude-graft) · [官网](https://graft.aadityamore.com/) · 个人维护

**Mac/Windows 上多开 Claude Desktop 账户并共享额度给 Claude Code 的工具**

让每个 Claude 账户各运行一个独立的 Claude Desktop 实例，常驻登录；当某个账户触及五小时或每周限额时，Claude Code 在同一会话中切换到下一个账户继续，聊天与文件留在原账户。提供账户排序、每周用量目标（50%–99%）、菜单栏用量显示、基于 Claude Code 本地转写的 token 统计、五小时窗口自动接力与全局听写。安装依赖已装好的 Claude Desktop；共享用量在 Mac 上需 macOS 15。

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

- 同一会话内跨账户接力，仅转移回答，聊天与文件不迁移
- 菜单栏显示各账户五小时与每周用量，及当前应答账户
- 从 Claude Code 本地转写计算 token 与 API 价格折算，数据不出本机
- 支持 Claude Code CLI 与 Pi 编码代理共用同一组账户

## 适用场景

- 多个 Claude 账户额度合并供 Claude Code 长时间使用
- 按周目标预留部分账户额度给定时任务
- 在任意应用中调用 Claude Desktop 的听写功能

## 场景标签

 · 领域:开发者工具/LLM 使用管理

## 证据(README 行号)

> L21: Every Claude account gets its own Claude Desktop, all open at once and each
> L52: **Shared usage.** As an account nears its limit, Claude Code carries on with the
> L74: **Claude Code CLI too.** Claude Code run from a terminal, an editor or an app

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fdb8b658217d` · [字段定义](../../DATASET.md)*
