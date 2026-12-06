# yetanothervan/handoff-driven-development

⭐ 10 · Python · MIT · 推送 2026-08-31 · [GitHub](https://github.com/yetanothervan/handoff-driven-development) · 个人维护

**为 LLM agent 开发者提供 spec + handoff 的规范系统**

面向与 LLM agent 协作的个人开发者和小团队的规范系统，由 specs（描述既有系统并要求保持真实的规格）与 handoffs（跨会话、跨任务传递未完成工作上下文）两部分组成，声称解决上下文卫生与任务/会话切换两个问题。仓库内含规格规则文档、起始规格地图、handoff 模板、track 索引与一个审计脚本 specs-audit.py（检查坏链、孤儿规格与缺失状态行），另提供可直接放入 agent 配置的 CLAUDE.md 块。应用方式为 clone 仓库或向 agent 提供固定 prompt。提供英文与俄文双语版本，英文为权威版本。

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

- spec-driven development + handoffs 的规范体系
- specs-audit.py 审计脚本检查坏链、孤儿规格与缺失状态行
- 提供可直接粘贴到 agent 配置的 CLAUDE-block.md
- 一条 prompt 即可让 agent 将该系统应用到既有项目

## 适用场景

- 用 LLM agent 开发时控制每个任务加载的上下文内容
- 多任务并行、会话频繁结束时恢复未完成工作的进度
- 为个人或小团队项目建立规格文档与工作轨道索引

## 场景标签

 · 领域:开发者工具/LLM 工作流

## 证据(README 行号)

> L5: A specification system for solo developers and small teams working with LLM agents. HDD = Spec-driven development + 
> L22: - specs-audit.py — audit script: broken links, orphaned specs, missing status lines
> L30: Clone it — or simply give your agent the link with this prompt, verbatim:

## 星数曲线

```mermaid
xychart-beta
    title "yetanothervan/handoff-driven-development 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-06 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f9edc910e075` · [字段定义](../../DATASET.md)*
