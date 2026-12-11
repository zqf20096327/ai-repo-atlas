# agentscope-ai/ReMe

⭐ 3,908 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/agentscope-ai/ReMe) · [官网](https://reme.agentscope.io/) · 组织维护

**给 AI agent 提供本地文件化长期记忆与主动任务调度的管理套件**

ReMe 是面向 AI agent 的本地优先记忆管理工具包：将对话与资源逐步沉淀为带 frontmatter 和 wikilink 的 Markdown 记忆文件，工作区下 session/daily/digest 目录承载记忆生命周期（capture→index→consolidate→recall），metadata 索引可重建。检索默认使用 BM25 与 wikilink 扩展，嵌入检索默认关闭、需显式启用并配置 API key。服务通过 CLI、HTTP、MCP 或 Python API 暴露，并提供插件接入 DeepSeek Harness、OpenClaw、Claude Code、Codex 等多种 agent 运行时；Proactive Runtime 支持事件与 cron 触发的任务调度。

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
- BM25、可选嵌入与 wikilink 扩展的行级检索
- 通过 CLI/HTTP/MCP/Python API 及插件接入多种 agent 运行时
- Proactive Runtime 按事件或 cron 调度任务并记录结果

## 适用场景

- 为个人助手或编码 agent 添加可本地掌控的长期记忆
- 多个 agent 共享同一份本地知识工作区
- 按定时或事件触发让 agent 跟踪任务进展并提醒

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16:  A local-first, self-evolving personal knowledge base for AI agents.
> L207: ReMe can run as a local memory service accessed through the CLI, HTTP API, or MCP server, or it can be embedded in
> L213: |**DeepSeek Harness**|Install `@agentscope-ai/reme-dsh-plugin` with `dsh plugin --profile web add @agentscope-ai/r

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/ReMe 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3785 --> 3919
    line [3796, 3798, 3802, 3807, 3812, 3813, 3820, 3827, 3829, 3828, 3832, 3842, 3849, 3860, 3862, 3866, 3873, 3883, 3887, 3891, 3892, 3893, 3899, 3908, 3908]
```

2026-11-12 3,796 → 2026-12-11 3,908（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e6c414754260` · [字段定义](../../DATASET.md)*
