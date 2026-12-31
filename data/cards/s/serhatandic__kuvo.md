# serhatandic/kuvo

⭐ 79 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/serhatandic/kuvo) · [官网](https://www.kuvo.run) · 个人维护

**多机统一桌面应用：在一处运行与管理多个 coding agent**

用 Rust 编写的桌面应用（GPUI），在用户的多台 Mac/Windows/Linux 机器上后台运行 coding agent 与 bot，通过端到端加密中继在单一界面聚合。核心机制：单一职责 bot（定时唤醒、记忆、主动通知）、bot 群聊协作、统一工作队列、跨机器配对（验证码+批准）、凭据 Vault（bot 不可见密码/SSH 密钥原文）、技能与 bot 市场。当前 0.8 为 beta，源码可得但禁止商用，不接受外部 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多台机器的 agent 会话聚合到一个桌面应用，后台常驻运行
- bot 单一职责设计：定时自唤醒、记忆、需要时通知用户
- Vault 凭据管理：bot 可使用网站密码与 SSH 密钥但看不到原文
- 可接入自有订阅计划、API key 或免费模型

## 适用场景

- 在多台电脑和服务器上统一管理 Claude Code/Codex 等 coding agent
- 用 bot 自动保持构建通过或处理支持邮件
- 多个 bot 在群聊中分工协作完成一个任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Kuvo runs coding agents and bots on every computer you own, and brings them together in one desktop app.
> L22: - **The agents you already use.** Claude Code, Codex, Grok Build, Antigravity and OpenCode, as their makers built t
> L49: Every computer runs its own Kuvo in the background. It runs the agents installed there, keeps their conversations, 

## 星数曲线

```mermaid
xychart-beta
    title "serhatandic/kuvo 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 76 --> 80
    line [77, 78, 79, 79]
```

2026-12-02 77 → 2026-12-31 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a949da7236ad` · [字段定义](../../DATASET.md)*
