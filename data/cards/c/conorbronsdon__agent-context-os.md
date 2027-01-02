# conorbronsdon/agent-context-os

⭐ 36 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/conorbronsdon/agent-context-os) · [官网](https://conorbronsdon.com/builds/agent-context-os/) · 个人维护

**为编码 agent 提供跨宿主的 Git 版上下文与工作流层**

Context OS 以 Git 仓库保存项目持久上下文（身份、当前工作、决策、工作流），内容为纯 Markdown 文件。为 Claude Code、Codex、OpenClaw、OpenCode、Cursor、Devin、Hermes Agent 等编码 agent 提供一级适配器，各宿主共享同一确定性生命周期内核，setup/checkpoint/close 请求经审核后生成带哈希校验的提案与回执；宿主原生记忆保持独立。提供发布版模板（含离线校验资产）与 git clone 源码两种启动方式，上下文迁移走选择性审核流程，集成能力默认关闭、需显式开启。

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

- 为 7 个编码 agent 提供一级适配器，共享同一生命周期内核
- 变更经审核生成哈希校验的提案与回执，宿主原生记忆分离
- 发布版附带 SHA256 校验、来源证明与离线验证文档
- 选择性迁移流程将既有对话/指令分类为 keep/verify/skip/archive

## 适用场景

- 在多个编码 agent 之间延续同一项目的上下文与工作流
- 把散落在聊天记录和项目指令里的持久信息收敛到可审核的仓库
- 为小团队或个人项目建立会话交接与决策日志机制

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Chat history, project instructions, and copied prompts drift apart. Context OS is a Git-backed context and workflow
> L15: Claude Code, Codex, OpenClaw, OpenCode, Cursor CLI, Devin CLI, and Hermes Agent have
> L25: |Work across coding agents|Provider-neutral state, skills, and lifecycle transitions live outside host adapters. Re

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/agent-context-os 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2027-01-02"]
    y-axis "stars" 34 --> 37
    line [36, 35, 36, 36]
```

2026-12-04 36 → 2027-01-02 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a10deb0e8b67` · [字段定义](../../DATASET.md)*
