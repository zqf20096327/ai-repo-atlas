# phantomyard/phantombot

⭐ 18 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/phantomyard/phantombot) · [官网](https://phantombot.bot/) · 组织维护

**本地优先的终端/聊天/编辑器持久 AI 人格代理**

Phantombot 为 AI harness 提供持久身份与长期记忆：记忆（日志/决策/知识库）、AES-256-GCM 加密凭据库、计划任务、浏览器操作、Telegram 与语音通道，可从 PhantomChat、终端或编辑器与同一人格交互。自带原生 harness，也可驱动已有的 Pi、Claude Code 或 Codex 安装，或任意 OpenAI 兼容端点。通过脚本安装并注册后台服务，需一个模型 API key；提供 doctor 健康检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨聊天、终端、编辑器会话的连续人格与可本地搜索的长期记忆
- 原生 harness 或复用已有 Pi/Claude Code/Codex 安装，支持 fallback
- AES-256-GCM 加密密钥库，人格状态保留在本机
- 计划任务、webhook 与邮件经威胁判定后沙箱运行

## 适用场景

- 在终端和编辑器中维护一个带记忆的长期 AI 助手
- 通过 Telegram 或 PhantomChat 随时与同一代理对话
- 给代理安排可跨重启存活的定时任务

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: Phantombot gives an AI harness a durable identity, long-term memory, encrypted
> L13: remembers. It ships with a native harness and can also drive your existing Pi,
> L20: Phantombot is the agent runtime of **Phantomyard**:

## 星数曲线

```mermaid
xychart-beta
    title "phantomyard/phantombot 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-25 18 → 2026-12-24 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `42cb74eaa37f` · [字段定义](../../DATASET.md)*
