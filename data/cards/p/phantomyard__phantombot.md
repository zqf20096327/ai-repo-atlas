# phantomyard/phantombot

⭐ 18 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/phantomyard/phantombot) · [官网](https://phantombot.bot/) · 组织维护

**终端/聊天/编辑器中的本地优先持久 AI 人格运行时**

为 AI harness 提供持久身份与长期记忆的本地优先运行时：记忆（日志/决策/知识库，本地可搜索）、AES-256-GCM 加密凭据库、计划任务与后台通知、内置浏览器控制。可经 PhantomChat（Nostr 端到端加密）、Telegram、终端或编辑器与同一人格交互；邮件/webhook/定时唤醒经威胁判定后在沙箱运行。自带原生 harness，也可驱动 Pi、Claude Code 或 Codex，或任何 OpenAI 兼容端点。提供 Rust 编写的安装脚本、后台服务与 doctor 健康检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨聊天/终端/编辑器的连续人格与可搜索长期记忆
- 原生 harness 或 Pi/Claude Code/Codex，支持任何 OpenAI 兼容端点
- AES-256-GCM 加密密钥库，人格状态留在本机
- 计划任务、后台通知与重启后存活的常驻服务

## 适用场景

- 在终端与编辑器中维护一个有长期记忆的 AI 助手
- 通过 Telegram 或加密聊天远程与本地人格交互
- 安排 AI 后台定时任务与健康检查通知

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L10: Phantombot gives an AI harness a durable identity, long-term memory, encrypted
> L40: - **Bring your own brain** — native harness (model list
> L42:  Pi, Claude Code, and Codex, with fallback; or any OpenAI-compatible endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "phantomyard/phantombot 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-28 18 → 2026-12-27 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `305ede2542e7` · [字段定义](../../DATASET.md)*
