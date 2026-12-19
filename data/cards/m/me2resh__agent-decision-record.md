# me2resh/agent-decision-record

⭐ 55 · JavaScript · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/me2resh/agent-decision-record) · [官网](https://agdr.dev) · 个人维护

**记录 AI 编码 agent 技术决策的开放文档标准（AgDR）**

扩展 ADR 的开放标准：AI 编码 agent 在做技术决策的同时，写出结构化 Markdown 文件记录上下文、备选方案、决策与代价权衡，并随代码提交到 docs/agdr/。提供 Markdown 与 JSON 两种序列化、JSON Schema、校验脚本与 CI workflow。零依赖可复制三文件（模板/Schema/校验器）采用，也可作为 Claude Code 插件、Codex/Cursor/Copilot/Windsurf 规则或系统提示接入。许可证为 CC BY 4.0，SPEC.md 为规范参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown + JSON 双序列化，附 schema 与 CI 校验器
- 提供 Claude Code 插件、Codex/Cursor/Copilot/Windsurf 规则与通用系统提示接入方式
- 强制元数据字段：agent、model、trigger、timestamp、status
- Y-statement 一行式决策摘要格式

## 适用场景

- 让 AI agent 写库选型/架构决策时自动留档原因
- 团队审计 PR 中 AI 做出的技术选择
- 新成员回溯 AI 生成代码背后的决策脉络

## 场景标签

 · 领域:开发工具/文档标准

## 证据(README 行号)

> L17: It is an open standard: a Markdown representation, a JSON serialization, schemas for both, and validators that CI r
> L56: AgDR is a plain standard, not a product. **You do not need ApexYard or any framework to use it.** The fastest metho

## 星数曲线

```mermaid
xychart-beta
    title "me2resh/agent-decision-record 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-28", "2026-11-30", "2026-12-06", "2026-12-19"]
    y-axis "stars" 52 --> 57
    line [53, 54, 55, 56, 55, 55]
```

2026-11-20 53 → 2026-12-19 55（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c583f084a840` · [字段定义](../../DATASET.md)*
