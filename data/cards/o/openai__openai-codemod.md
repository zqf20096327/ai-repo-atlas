# openai/openai-codemod

⭐ 128 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/openai/openai-codemod) · 组织维护

**让 Codex 按可审计流程执行技术迁移的技能插件**

CodeMod 是一个 skills-only 的 Codex 插件，用于规划并执行迁移到其他技术的工作流：使用 GitHub Issues、Linear、Jira Cloud、ChatGPT Space 或 Git-backed records 作为记录源，配合已审查的源行为、目标测试与独立验证来分阶段转换代码。它本身不含 MCP 服务器、本地工作流数据库或应用界面，取代了此前基于 SQLite 的应用版本；0.2 版本线不再支持恢复旧版 .codemod/state.sqlite3 项目。工作流分七步，意图、行为目录、迁移简报等变更需人工批准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七步默认迁移工作流，各阶段可独立运行
- 支持 GitHub Issues / Linear / Jira Cloud / ChatGPT Space / Git-backed 记录源
- 通过一条迁移集成分支与一个累计 PR 交付变更
- 关键文档与约束变更需人工批准

## 适用场景

- 在 Codex 中对仓库进行分阶段技术迁移
- 需要 reviewed 源行为、目标测试与独立验证的企业级迁移
- 在已有迁移项目中恢复并继续未完成的工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: CodeMod is a skills-only plugin. It uses the selected record provider directly;
> L34: You need Codex and Git sources with an HTTPS or SSH remote and a committed baseline.
> L81: codemod:workflow coordinates the seven-step default

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-codemod 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 140
    line [11, 62, 68, 72, 79, 81, 83, 86, 92, 95, 96, 111, 121, 122, 124, 127, 128, 129, 128, 128]
```

2026-12-04 11 → 2027-01-02 128（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `4dd325ae9a18` · [字段定义](../../DATASET.md)*
