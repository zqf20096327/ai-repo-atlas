# koed-labs/koed

⭐ 26 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/koed-labs/koed) · [官网](https://koed.ai/) · 组织维护

**给 AI 编码 agent 提供本地长期记忆层：跨会话记住决策与上下文**

Koed 在后台捕获 Codex、Claude Code 等 AI 编码客户端的会话记录，存入本地 Postgres/pgvector，并通过 memory_answer MCP 工具向 AI 客户端提供带引用的检索记忆，使新会话继承上一次的决策与失败尝试。数据留在本机或自管服务器，隐私由本地过滤模型、Capture 策略与暂停开关控制。通过 pnpm 从源码运行，提供 Desktop 界面与 Server 安装包；单设备使用，设备同步默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台零操作捕获 Codex/Claude Code/Pi/Antigravity/Grok Build 会话
- memory_answer MCP 工具返回带引用证据的检索结果
- 本地优先：Postgres、pgvector 与模型运行于 KOED_HOME，无 Docker 无云账号
- Capture 策略、暂停与本地隐私过滤模型控制记忆保留与脱敏

## 适用场景

- 让编码 agent 记住项目决策与失败尝试，减少重复解释
- 团队服务器上部署共享记忆供多个客户端检索
- 浏览和审计 agent 会话记录并管理隐私过滤

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L18: Koed ends that. It captures your AI coding sessions in the background and gives
> L37: - **Recall with receipts.** The `memory_answer` MCP tool gives your AI Client
> L5: Long-term memory for agents. Private, local, and yours.

## 星数曲线

```mermaid
xychart-beta
    title "koed-labs/koed 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-09", "2026-12-12", "2026-12-25"]
    y-axis "stars" 14 --> 27
    line [15, 22, 23, 24, 25, 26, 26]
```

2026-11-26 15 → 2026-12-25 26（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `493c31ffe9e6` · [字段定义](../../DATASET.md)*
