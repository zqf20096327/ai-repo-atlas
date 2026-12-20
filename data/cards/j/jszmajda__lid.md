# jszmajda/lid

⭐ 126 · HTML · MIT · 推送 2026-12-19 · [GitHub](https://github.com/jszmajda/lid) · [官网](https://linked-intent.dev) · 个人维护

**给用 AI 编码代理的开发者提供设计先行的规范化开发方法论**

Linked-Intent Development 是一套面向 agentic coding 的 spec-driven 开发方法论，以 Claude Code 插件形式提供两个核心插件：linked-intent-dev 执行 HLD→LLD→EARS→测试→代码的设计先行流程，arrow-maintenance 通过 docs/arrows/ 索引跟踪大规模项目中的规格与代码一致性。非 Claude Code 用户（Cursor、Aider、Codex 等）可通过指向 AGENTS.md 的规则文件使用同一流程。限制：需要使用者遵守设计阶段的评审纪律。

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

- 设计文档链 HLD→LLD→EARS→Tests→Code，规格为唯一事实源
- 每个 EARS 规格带语义 ID，代码行为可机械追溯到规格
- 两个核心插件加 markdown 模板，兼容其他 agentic 编码工具
- opt-in 的 bidirectional-differential 技能做规格与代码双向一致性审计

## 适用场景

- 新项目启动前与 AI 代理对齐设计意图，减少返工
- 大型项目跨会话跟踪规格与代码的一致性
- 团队共享的项目级规则文件配置

## 场景标签

 · 领域:软件开发方法/开发者工具

## 证据(README 行号)

> L10: A structured design-before-code methodology for agentic coding. Stop building the wrong thing — get alignment on *w
> L83: **Two core Claude Code plugins** for linked-intent development, plus rule-file adapters for other agentic coding to
> L96: See the experimental plugin README for an end-user walkthrough; lifecycle and design rationale live in `docs/intent

## 星数曲线

```mermaid
xychart-beta
    title "jszmajda/lid 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20"]
    y-axis "stars" 118 --> 127
    line [119, 120, 121, 122, 123, 124, 125, 126, 126]
```

2026-11-21 119 → 2026-12-20 126（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6c2716c0ea02` · [字段定义](../../DATASET.md)*
