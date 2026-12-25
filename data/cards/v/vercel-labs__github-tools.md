# vercel-labs/github-tools

⭐ 150 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/vercel-labs/github-tools) · [官网](https://github-tools.com) · 组织维护

**给 agent 接入 GitHub API 的类型化工具层（101 个工具+审批）**

TypeScript 编写的 GitHub 工具层，将 GitHub API 封装为 AI SDK 工具供 agent 调用：101 个工具覆盖仓库、分支、PR、issue、讨论、通知、提交、release、checks、搜索、gist 与 workflows。提供 10 个内置可组合 preset 按任务裁剪工具面、写操作默认人工审批、guardrails 在请求到达 GitHub 前拦截、dryRun 影子模式不落写，且通过 "use step" 步骤函数支持在 Vercel Workflow 中持久化重试。与 eve、AI SDK、TanStack AI、Vercel Workflow、Chat SDK 配合使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 101 个类型化 GitHub 工具，写操作默认需人工审批
- 10 个内置可组合 preset（code-review、issue-triage、ci-ops 等）按场景裁剪工具集
- guardrails 在请求发出前拦截越权与疑似凭据输入
- dryRun 影子模式与 "use step" 持久化执行

## 适用场景

- 为开源仓库搭建自动代码审查或 issue 分拣 agent
- 构建需人工审批后才执行写操作的 GitHub 机器人
- 在 Vercel Workflow 中运行可从崩溃/重启恢复的长任务 agent

## 场景标签

`代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Give any agent GitHub access.** A typed tool layer for GitHub AI agents, with presets, human approval, and durabl
> L16: They all reach the GitHub API, but none of them were built as an agent's tool layer. An agent still needs a schema 
> L37: 101 tools cover repositories, branches, pull requests and their artifacts, issues, reactions, discussions, notifica

## 星数曲线

```mermaid
xychart-beta
    title "vercel-labs/github-tools 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 144 --> 151
    line [145, 146, 145, 146, 147, 146, 147, 148, 150, 150]
```

2026-11-26 145 → 2026-12-25 150（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fc79a22ea570` · [字段定义](../../DATASET.md)*
