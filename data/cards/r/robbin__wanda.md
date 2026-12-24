# robbin/wanda

⭐ 140 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/robbin/wanda) · [官网](https://wandabot.app) · 个人维护 · 中文 README

**本地优先的个人 AI Bot 中心：聚合记忆与资产，接 Telegram/Paseo**

一个轻量的本地 Personal Bot hub，聚焦管理代理时代的个人数据资产：偏好、长期记忆、自进化技能、脱敏对话存档、隔离凭据、定时任务与个人知识库，集中存放在 ~/.wanda/ 下。自身不实现 agent 循环，中间层对接本地 agent CLI（默认 Google Antigravity CLI 的 acp 模式，另支持 Claude Code、Codex CLI、Pi Agent，按 profile 选择），入口层支持 Telegram（Bot 模式）与 Paseo（Agent 模式），两端共享同一份大脑。核心机制包括四层记忆边界与 SQLite FTS5 历史检索、L0–L2 渐进式披露、技能提案审批与快照回滚。要求 macOS/Linux 与 Node.js >= 24。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层记忆结构与 SQLite FTS5 历史检索，支持 MCP recall 与 /history 问答卡片
- 技能生命周期管理：提案、遥测、审批与多文件快照回滚
- 对接四类本地 agent CLI，自身零 LLM SDK，仅依赖 grammy 与 zod
- 多 Bot 共享基础运行时，支持只读共享 USER.md 与 skills 优先级合并

## 适用场景

- 通过 Telegram 私聊管理个人长期记忆与知识库
- 在桌面端 Paseo 与移动端 Telegram 之间共享同一 bot 大脑
- 为多个用途创建独立 bot 并共享技能库

## 场景标签

`Agent 记忆` `AI 助手` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L26: A lightweight, local Personal Bot hub built to capture and compound what matters most in the agent era: your person
> L34: Wanda does not spend energy building UI/UX or reinventing an agent loop. It sits cleanly in the middle—powered by t
> L47: - Bottom layer (`agy` / `claude` / `codex` / `pi`): model auth, subscriptions, tool execution, MCP, and general ski

## 星数曲线

```mermaid
xychart-beta
    title "robbin/wanda 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 136 --> 141
    line [137, 140]
```

2026-12-23 137 → 2026-12-24 140（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `da739c395b8d` · [字段定义](../../DATASET.md)*
