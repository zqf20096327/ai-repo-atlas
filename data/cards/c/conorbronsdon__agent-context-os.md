# conorbronsdon/agent-context-os

⭐ 36 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/conorbronsdon/agent-context-os) · [官网](https://chainofthought.show/go/agent-context-os) · 个人维护

**为编码 Agent 提供跨宿主的 Git 持久化上下文与工作流层**

Context OS 将项目持久上下文（身份、进行中工作、决策记录、工作流）保存在 Git 管理的 Markdown 仓库中，供多个编码 Agent 读取和更新。Claude Code、Codex、OpenClaw、OpenCode、Cursor CLI、Devin CLI 与 Hermes Agent 提供一等适配器，适配器路由到共享仓库状态，通过确定性生命周期内核把经审阅的 setup/checkpoint/end 请求转换为带哈希校验的提案与回执。提供从 ChatGPT、Claude、Gemini 等来源的迁移工作流，导入是选择性的，外部能力默认不启用。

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

- 7 个编码 Agent 的一等适配器共享同一仓库状态
- 生命周期操作产出哈希校验的提案与回执，经人工审阅后应用
- 发布资产附带 SHA256SUMS 与离线校验文件
- 选择性迁移工作流将既有聊天与指令转为可审阅文件

## 适用场景

- 在 Claude Code 与 Codex 之间延续同一项目的上下文与决策
- 把散落在聊天记录中的项目上下文整理为可审阅的仓库文件
- 团队希望编码 Agent 遵循固定工作流并留存决策日志

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Keep durable project context and workflows in a Git-backed repository that supported coding agents can read and upda
> L13: Chat history, project instructions, and copied prompts drift apart. Context OS is a Git-backed context and workflow
> L18: adapters route to shared repository state, with a deterministic lifecycle kernel

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/agent-context-os 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 31 --> 37
    line [32, 33, 34, 35, 36, 35, 36, 36]
```

2026-11-18 32 → 2026-12-17 36（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `31a18ce6ffe0` · [字段定义](../../DATASET.md)*
