# anmol26rajput/agent-model-router

⭐ 3 · JavaScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/anmol26rajput/agent-model-router) · 个人维护

**为编码 agent 按任务难度路由到最便宜模型的技能**

一个安装到多种编码 agent 中的技能：每次任务前先判定难度分为 light/regular/heavy 三档，同档任务由主模型完成，不同档则交给锁定对应模型的 helper 子代理执行，回复附带路由标签。失败时任务自动上移一档；写入简报文件在 helper 间共享项目上下文（不存密钥）。支持自动/手动两种模式，按项目保存偏好；附带卸载命令精确还原改动。README 自述小样本实测成本约降 9%，并注明样本量不足以证明普适。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 light/regular/heavy 三档为每条消息选择 Haiku/Sonnet/Opus，helper 失败自动上移一档
- 支持 Claude Code、Codex、Gemini CLI、GitHub Copilot 等多种 agent，各标注已验证/未验证状态
- 通过 .model-router/context.md 在 helper 间共享项目上下文，约 40 行以内且不存密钥
- 自动/手动两种模式，卸载命令逐字节还原指令文件

## 适用场景

- 降低编码 agent 日常小改动消耗的 token 成本
- 让重构、安全修复等复杂任务自动落到更强模型
- 在未验证的 agent 上先用手动模式获取换模型建议

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: One skill. Every agent. It sizes up each message and hands the work to the cheapest model that can do it well.
> L117: Most coding agents can now run helper agents locked to one model, and that's what the router uses. Honesty matters
> L28: agent-model-router sits inside your agent and asks one question before every task: **how hard is this, really?**

## 星数曲线

```mermaid
xychart-beta
    title "anmol26rajput/agent-model-router 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e46156afc567` · [字段定义](../../DATASET.md)*
