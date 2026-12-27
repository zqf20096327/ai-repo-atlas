# serhatandic/kuvo

⭐ 78 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/serhatandic/kuvo) · [官网](https://www.kuvo.run) · 组织维护

**把多台电脑上的编码 agent 和 bot 汇总到一个桌面应用**

Kuvo 是一个跨 Mac/Windows/Linux 的桌面应用：在用户自己的电脑或服务器上运行 Claude Code、Codex、Grok Build、Antigravity、OpenCode 等编码 agent，并以单一界面统一管理。机制包括：每台机器后台各跑一个 Kuvo 进程、通过端到端加密中继互联、以专职 bot（定时唤醒、记忆）分发任务、群聊协作、统一工作队列、凭据 Vault 与技能/机器人市场。当前 0.8 处于 beta；许可为 PolyForm 非商用 1.0.0，商用需另行书面授权，且不接受外部 PR。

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

- 跨多台机器统一管理编码 agent 与 bot，通过端到端加密中继互联
- 群聊中多个 bot/会话协作，Bot 具备定时唤醒与记忆
- Vault 凭据管理：bot 可使用密码/SSH 密钥而不可见其内容
- 以 Rust 编写，提供 skills、kuvo-import.json、kuvo-wake 等扩展接口

## 适用场景

- 在多台个人电脑和服务器上统一调度编码 agent
- 让专职 bot 轮值守护构建或处理支持邮件
- 与团队共享一组技能和现成 bot

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Kuvo runs coding agents and bots on every computer you own, and brings them together in one desktop app.
> L22: - **The agents you already use.** Claude Code, Codex, Grok Build, Antigravity and OpenCode, as their makers built t

## 星数曲线

```mermaid
xychart-beta
    title "serhatandic/kuvo 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2026-11-28 77 → 2026-12-27 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e0d3b377eb8f` · [字段定义](../../DATASET.md)*
