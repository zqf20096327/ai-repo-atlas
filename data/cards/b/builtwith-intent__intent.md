# builtwith-intent/intent

⭐ 28 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/builtwith-intent/intent) · [官网](https://builtwithintent.dev) · 组织维护

**把代码背后的意图记录入库，供团队与编码 Agent 共读的 CLI**

用 Rust 编写的 CLI，在仓库内管理一组持久化对象：核心概念是 steel thread（一条意图端到端跟踪，拆分为工作包并声明验收标准），验收状态由验收测试或具名证据计算得出而非人工断言。配套单一事实来源的 store、生成式视图、规则库、按语言 critic 与提交时门禁，拒绝破坏项目声明规则的变更。通过 AGENTS.md/CLAUDE.md、session hooks 与规则库等接口对接编码 Agent。通过 Homebrew 安装（macOS Apple silicon 与 Linux），其余平台需从源码构建。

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

- steel thread 意图跟踪：目标、工作包与验收标准，满足状态由记录计算
- commit-time gates 拒绝违反项目声明规则的变更
- 面向 LLM 的表层：AGENTS.md/CLAUDE.md、session hooks、规则库与按语言 critic
- 仓库自举：Intent 本身使用 Intent 管理（intent/ 目录即示例）

## 适用场景

- 让编码 Agent 在每次会话读取项目的设计理由与约束
- 记录被否决的设计选项及其原因，随代码一同演进
- 按验收标准判定一条开发意图是否完成

## 场景标签

 · 领域:开发者工具/工程流程

## 证据(README 行号)

> L17: A CLI, written in Rust, that manages a small set of durable objects inside your repository. A machine-level daemon,
> L74: ## Working with coding agents
> L76: Intent's LLM-facing surface — the root config files (`AGENTS.md`, `CLAUDE.md`, `usage-rules.md`), the session hooks

## 星数曲线

```mermaid
xychart-beta
    title "builtwith-intent/intent 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-23", "2026-12-25"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-12 27 → 2026-12-25 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `1523011ed5dc` · [字段定义](../../DATASET.md)*
