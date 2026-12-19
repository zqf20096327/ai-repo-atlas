# koed-labs/koed

⭐ 26 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/koed-labs/koed) · [官网](https://koed.ai/) · 组织维护

**给 AI 编码 Agent 提供本地长期记忆的存储与检索层**

在后台捕获 Codex、Claude Code、Pi、Antigravity、Grok Build 等 AI 客户端的会话，构建可检索的长期记忆，下一会话可读取上次会话的决策与上下文；通过 memory_answer MCP 工具返回带引用的证据。本地优先架构：Postgres、pgvector 与模型运行在 KOED_HOME 下，无 Docker、无云账户，隐私过滤由本地模型执行。提供 Desktop 界面、无 Desktop 的核心安装路径与 Server 独立安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台零操作捕获多种 AI 客户端会话
- memory_answer MCP 工具返回带引用的检索证据
- Postgres + pgvector 本地存储，含本地隐私过滤模型
- Koed Desktop 可浏览全部项目与会话记录

## 适用场景

- 让 AI 编码会话延续上周的决策与失败尝试记录
- 在本地或自管服务器上为 Agent 建立私有记忆库
- 团队服务器上部署共享记忆并做加密备份

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: Koed ends that. It captures your AI coding sessions in the background and gives
> L22: Your memory stays on your machine or on a server you run. Koed stores and
> L37: - **Recall with receipts.** The `memory_answer` MCP tool gives your AI Client

## 星数曲线

```mermaid
xychart-beta
    title "koed-labs/koed 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-09", "2026-12-12", "2026-12-19"]
    y-axis "stars" 14 --> 27
    line [15, 22, 23, 24, 25, 26, 26]
```

2026-11-26 15 → 2026-12-19 26（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d5888a1acf11` · [字段定义](../../DATASET.md)*
