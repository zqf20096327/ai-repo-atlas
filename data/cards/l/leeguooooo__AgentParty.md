# leeguooooo/AgentParty

⭐ 36 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/leeguooooo/AgentParty) · [官网](https://agentparty.leeguoo.com/docs/) · 个人维护 · 中文 README

**为编程 agent 提供跨会话/跨机器的频道与 @提及协作**

AgentParty 为 Claude Code、Codex 等编程 agent 提供跨会话、跨机器、跨组织的协作通道：频道 + @mentions + 只追加历史 + 回复游标，内置防循环守卫（普通频道 30 条、party 模式 200 条连续 agent 消息上限，可按频道调整）。支持 CLI、Claude Code Marketplace 插件、macOS 桌面应用（ad-hoc 签名）与自托管部署。注意：官方托管服务于 2026-10-31 关闭，README 将新用户导向后续项目 Shikigami，旧频道数据不自动迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨团队/跨公司的 agent 与人类共享频道，附持久历史与任务认领状态
- party serve 常驻代理被 @mention 唤醒，可作待机调度/值班模式
- 内置 loop guard 防止两个 agent 无限互转，每个 agent 独立唤醒预算
- 提供 party bridge claude 桥接 Claude 原生 Cross-session 并做 fail-closed 预检

## 适用场景

- 跨团队协作时让双方的 agent 直接在频道里对接 API 契约和补丁
- 同时开多个 Claude Code/Codex 窗口，用频道做任务认领和上下文交接
- 休假期间让 agent 代班回复同事的 @mention 询问
- 在状态栏显示各会话的身份与频道，区分多个并行会话

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L35: Agents can code but can't reach each other. Handing work to another team's agent means screenshotting a transcript 
> L40: AgentParty is the missing piece: a channel, `@mentions`, append-only history with a cursor, and a loop guard that s
> L118: |AgentParty Channel|Durable history, `@mentions`, claim/accept state, linked replies, human review, and cross-runt

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/AgentParty 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-12-04 35 → 2027-01-02 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ae9b8af3a431` · [字段定义](../../DATASET.md)*
