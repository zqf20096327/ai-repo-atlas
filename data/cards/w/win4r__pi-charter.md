# win4r/pi-charter

⭐ 14 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/win4r/pi-charter) · [官网](https://www.youtube.com/@AIsuperdomain) · 个人维护 · 中文 README

**为 Pi 编码 agent 提供规格驱动、代码强制的多 agent 交付流水线**

作为 Pi 编码 agent 的扩展安装，把一次代码变更固化为 charter（brief/spec/design 文档），用户批准后由代码状态机驱动实现者、检查门、审计者与可选精简者等分离 agent 执行，并从记录的事实生成报告。强制机制包括：仅用户可批准、批准后文档哈希冻结、审计者只能写临时目录、agent 会话相互隔离、检查失败不进审计、循环有预算与超时。需 Pi 1.5+ 与 Node.js 22.19+，git 可选但提供快照回滚能力。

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

- 代码强制的状态机：模型无法自行批准规格、跳过审计或修改已冻结的契约
- charter_lint 在批准前确定性检查文档的结构、可追溯性与占位符
- 实现、检查、审计、精简在单次工具调用内完成，审计支持并行分片
- git 快照提供变更文件清单、审计者改动回滚与 /charter rollback

## 适用场景

- 用规格驱动的流程让多个 agent 协作完成一次代码变更
- 需要独立审计者核验实现是否符合验收标准的团队
- 希望 agent 交付报告基于记录事实而非模型自我总结

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Spec-driven delivery for the Pi coding agent: you and the model write a short contract for one change (a *charter*),
> L7: The workflow is a state machine enforced by code. A model cannot approve its own spec, skip the audit, edit the cont
> L18: Requirements: Pi 1.5 or later, Node.js 22.19 or later. Git is optional but recommended (see what git adds).

## 星数曲线

```mermaid
xychart-beta
    title "win4r/pi-charter 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `6c120591362e` · [字段定义](../../DATASET.md)*
