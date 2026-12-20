# conorbronsdon/agent-context-os

⭐ 36 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/conorbronsdon/agent-context-os) · [官网](https://chainofthought.show/go/agent-context-os) · 个人维护

**跨编码 Agent 的 Git 托管上下文与工作流层，供开发者使用**

Context OS 将持久项目上下文（身份、当前工作、决策记录、工作流）以纯 Markdown 文件存放在 Git 仓库中，供 Claude Code、Codex、Hermes、OpenClaw、Cursor、Devin 等编码 Agent 读写。各宿主通过一等适配器接入共享仓库状态，由确定性生命周期内核把 setup/checkpoint/end 请求转为哈希校验的提案与回执，更新需人工审查后应用。迁移工作流支持从 ChatGPT、Claude、Gemini 等来源选择性导入上下文。Cursor IDE 路径为实验性。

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

- Git 托管的持久上下文：身份、项目、决策、工作流以纯 Markdown 存储
- 确定性生命周期内核：哈希校验提案与回执，变更经审查后应用
- 多宿主一等适配器（Claude Code/Codex/Devin/Hermes 等），宿主原生记忆保持分离
- 选择性迁移工作流：清单化→分类（保留/核验/跳过/归档）→映射到规范文件

## 适用场景

- 在多个编码 Agent 之间延续同一项目的上下文与工作流
- 整理散落在聊天记录和项目指令中的持久决策
- 为个人或团队项目建立可审查的 Agent 会话交接机制

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Chat history, project instructions, and copied prompts drift apart. Context OS is a Git-backed context and workflow
> L15: Claude Code, Codex, OpenClaw, OpenCode, Cursor CLI, Devin CLI, and Hermes Agent have
> L18: adapters route to shared repository state, with a deterministic lifecycle kernel

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/agent-context-os 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-20"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 35, 36, 36]
```

2026-11-21 33 → 2026-12-20 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `823c74545b5f` · [字段定义](../../DATASET.md)*
