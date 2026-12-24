# rigour-labs/rigour

⭐ 31 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rigour-labs/rigour) · [官网](https://www.rigour.run/) · 组织维护

**给编码 Agent 注入团队评审记忆的 CLI：修复变教训防重犯**

以 CLI 形式运行的团队编码记忆工具：读取历史修复、评审记录与团队书面规则，在编码 Agent 编辑文件前生成带出处的简报（brief），push 前对分支做检查，可将修复提交转化为可复用的检查教训，并通过自托管 Postgres 数据库在团队间共享教训。内置检查在本地运行，无需模型或 API key；可选接入模型评审者。通过 npm 分发，需 Node.js 22.13+。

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

- 编辑前简报：为待改文件生成带来源的提示（规则/教训/历史修复）
- push 前检查：与目标分支对比并运行类型检查与相关测试
- learn 命令将修复提交转化为教训，指向同类问题代码
- 经自托管数据库共享团队教训，代码不出本地

## 适用场景

- 避免团队第二次犯同一 bug
- 让 Claude Code/Cursor/Codex 编辑前了解团队规则
- push 前拦截可证明的错误与真实凭证泄漏

## 场景标签

`Agent 记忆` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Rigour briefs your coding agent before it edits, using your team's own review history.** It reads your fixes,
> L83: - **Claude Code:** briefed automatically before the first edit to each file.

## 星数曲线

```mermaid
xychart-beta
    title "rigour-labs/rigour 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-24"]
    y-axis "stars" 28 --> 32
    line [29, 31, 31]
```

2026-11-21 29 → 2026-12-24 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9d0f443ded05` · [字段定义](../../DATASET.md)*
