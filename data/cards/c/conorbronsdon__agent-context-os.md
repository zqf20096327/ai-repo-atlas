# conorbronsdon/agent-context-os

⭐ 36 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/conorbronsdon/agent-context-os) · [官网](https://chainofthought.show/go/agent-context-os) · 个人维护

**为编程 agent 提供跨主机的 Git 版本化上下文与工作流层**

以纯 Markdown 文件在 Git 仓库中保存持久化项目上下文（身份、当前工作、决策记录、工作流），供编程 agent 读取与更新。为 Claude Code、Codex、OpenClaw、OpenCode、Cursor、Devin、Hermes Agent 提供一级适配器，各主机路由到共享仓库状态，由确定性生命周期内核将 setup/checkpoint/end 请求转为哈希校验的提案与回执。迁移流程支持从 ChatGPT、Claude、Gemini 等导出中选择性导入；所有变更需人工评审，主机原生内存保持分离。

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

- 7 个编程 agent 一级适配器共享同一仓库状态与生命周期内核
- setup/checkpoint/end 产出哈希校验提案与回执，变更需人工评审
- 源中立的迁移工作流：选择-分类-映射-校验五步导入既有上下文
- 发布版附带离线验证文件与 SHA256SUMS 校验

## 适用场景

- 在多个编程 agent 之间延续同一项目的上下文与会话交接
- 把散落的聊天记录、项目指令整理成可评审的持久上下文文件
- 团队用 Git 评审流程管理 agent 的决策记录与工作流

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Chat history, project instructions, and copied prompts drift apart. Context OS is a Git-backed context and workflow
> L15: Claude Code, Codex, OpenClaw, OpenCode, Cursor CLI, Devin CLI, and Hermes Agent have
> L25: |Work across coding agents|Provider-neutral state, skills, and lifecycle transitions live outside host adapters. Re

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/agent-context-os 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-23"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 35, 36, 36]
```

2026-11-24 33 → 2026-12-23 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c7f3d064b876` · [字段定义](../../DATASET.md)*
