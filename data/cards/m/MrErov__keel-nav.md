# MrErov/keel-nav

⭐ 3 · JavaScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/MrErov/keel-nav) · 个人维护

**人主导的 5 阶段 AI 软件工程协议：规范驱动 AI 编码**

keel-nav 是一套以纯 Markdown 交付的软件工程方法论，包含 5 个阶段的 meta-skill：上下文引导、轻量 SDD 加盲审、严格 TDD、ODD 垂直切片与漂移控制。人类扮演 Navigator 决定做什么，AI agent 在阶段门内执行。协议与具体 harness 无关，可在 OpenCode、Claude Code、Cursor 等环境中手动跟随提示词执行，也可通过 Poseidon Agent 等可选引擎自动推进规格状态。无安装器、无运行时依赖，各 meta-skill 声明预估 token 消耗。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 5 阶段协议以纯 Markdown meta-skill 交付，无 SDK 与专有格式
- Goldfish 盲审：无聊天记忆的隔离子 agent 审查规格
- 每个 meta-skill 声明预估 token 成本，token 经济作为设计约束
- 为 OpenCode/Claude Code/Cursor 等提供薄适配入口

## 适用场景

- 在 AI agent 参与的编码项目中强制先写规格与测试再写代码
- 跨多个会话的长期项目防止上下文腐化
- 用盲审子 agent 对规格做无偏差审查

## 场景标签

`提示工程` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5:  keel-nav is a harness-agnostic, 5-phase engineering protocol.
> L34: Five phases. Each phase is a single meta-skill in pure Markdown. **Human commands, AI executes within bounds.**
> L72: 2. **Truly agnostic.** Pure Markdown. No SDK, no proprietary YAML, no lock-in.

## 星数曲线

```mermaid
xychart-beta
    title "MrErov/keel-nav 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-11-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-11-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `b9f1f520bdc3` · [字段定义](../../DATASET.md)*
