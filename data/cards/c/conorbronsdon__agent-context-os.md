# conorbronsdon/agent-context-os

⭐ 36 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/conorbronsdon/agent-context-os) · [官网](https://chainofthought.show/go/agent-context-os) · 个人维护

**给编码 agent 的 Git 化上下文与工作流管理层**

以 Git 仓库为载体的上下文与工作流层：把身份、当前项目、已定决策、工作流存为可审查的 Markdown 文件，供多个编码 agent 通过适配器读取与更新。提供确定性生命周期内核，将 setup/checkpoint/close 请求转为带哈希校验的提案与回执；迁移工作流把既有聊天与指令导出为可审查文件。限制：不自动抓取账号、不同步产品 UI、集成默认不启用；Cursor IDE 为实验性支持。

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

- Claude Code、Codex、Devin、Hermes Agent 等多个编码 agent 的一级适配器，共享同一仓库状态
- 确定性生命周期内核：setup/checkpoint/end 生成哈希校验的提案与回执
- 源中立的迁移工作流：选择、分类（keep/verify/skip/archive）并映射既有上下文
- 发布版本附带 SHA256 校验与离线验证文件

## 适用场景

- 在 Claude Code 与 Codex 等多个 agent 间保持项目上下文一致
- 把分散的聊天记录、项目指令整理为可审查的持久上下文
- 通过 reviewed handoff 在会话间交接工作状态

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Chat history, project instructions, and copied prompts drift apart. Context OS is a Git-backed context and workflow
> L15: Claude Code, Codex, OpenClaw, OpenCode, Cursor CLI, Devin CLI, and Hermes Agent have

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/agent-context-os 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-25"]
    y-axis "stars" 34 --> 37
    line [35, 36, 35, 36, 36]
```

2026-11-26 35 → 2026-12-25 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0a2063c35379` · [字段定义](../../DATASET.md)*
