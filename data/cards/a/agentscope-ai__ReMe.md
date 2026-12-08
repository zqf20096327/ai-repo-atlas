# agentscope-ai/ReMe

⭐ 3,899 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/agentscope-ai/ReMe) · [官网](https://reme.agentscope.io/) · 组织维护 · 中文 README

**面向 AI Agent 的本地优先自演化记忆库与管理套件**

ReMe 将对话与外部资源逐步整理为可读、可编辑、可搜索的 Markdown 记忆文件（frontmatter + wikilink），索引与生成元数据可重建。提供 capture→index→consolidate→recall 的记忆生命周期，检索基于 BM25、可选嵌入与 wikilink 扩展。可通过 CLI、HTTP API、MCP、SKILL.md 或 Python API 接入各类 Agent 运行时，并提供 Proactive Runtime 按事件或 cron 调度任务。需 Python 3.11+；基础文件操作与 BM25 检索无需 LLM 凭据，嵌入检索与记忆演化需另行配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆以普通 Markdown 文件存储，用户可直接查看、编辑、备份
- BM25 + 可选嵌入 + wikilink 扩展的行级检索
- 通过插件接入 DeepSeek Harness、OpenClaw、Claude Code、Codex、Hermes 等多种 Agent 运行时
- Proactive Runtime 支持事件触发与 cron 时间触发并记录提醒

## 适用场景

- 为个人助理或编码 Agent 提供跨运行时共享的本地长期记忆
- 让 Agent 自动沉淀对话中的事实、偏好与流程知识
- 按事件或定时计划让 Agent 跟进任务并提醒用户

## 场景标签

`Agent 记忆` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L207: ReMe can run as a local memory service accessed through the CLI, HTTP API, or MCP server, or it can be embedded in
> L37: - **One memory workspace works across agents.** Personal assistants, coding agents, and other agent runtimes can sh

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/ReMe 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3758 --> 3905
    line [3770, 3784, 3792, 3796, 3798, 3802, 3807, 3812, 3813, 3820, 3827, 3829, 3828, 3832, 3842, 3849, 3860, 3862, 3866, 3873, 3883, 3887, 3891, 3892, 3893, 3893]
```

2026-11-08 3,770 → 2026-12-08 3,893（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a12cd5e5f766` · [字段定义](../../DATASET.md)*
