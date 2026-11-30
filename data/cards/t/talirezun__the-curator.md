# talirezun/the-curator

⭐ 108 · JavaScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/talirezun/the-curator) · 组织维护

**本地优先的个人/团队知识库与 agent 记忆库，输出自有 markdown wiki**

一个本地应用，把用户读过的资料（PDF、Markdown、文本）转成互相链接的 markdown wiki，页面随新来源更新而非复制累积；再向上叠加两层：可选的团队共享脑，以及面向 coding agent 的项目记忆——项目状态、交接（handoff）与基础文档，通过 MCP 桥或 `my-curator` 命令行在会话、机器、模型间续接。所有内容以纯 markdown 存放在用户自己的 GitHub 私有仓库，可在 Obsidian 中阅读。Windows/Mac 提供安装包，Linux 以本地服务器+浏览器运行；需自备 AI 供应商 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类上下文管理：累积型 wiki、取代型工作状态、整篇替换的基础文档
- 通过 MCP 桥与 `my-curator` CLI 供 agent 读写项目记忆
- 按 token 计的读取预算（0 到 200k 七档）控制 handed 给 agent 的上下文量
- 纯 markdown 存储，同步到用户自有 GitHub 私有仓库，可在 Obsidian 阅读

## 适用场景

- 把长期阅读积累成可提问的互联个人 wiki
- 让 coding agent 在跨会话/换模型/换机器后续接项目进度
- 团队共建共享知识库
- 把项目架构与约定作为 agent 的必读基础文档

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L66: A local app that turns what you read into a compounding wiki, shares it with a cohort, and holds
> L118: |work across sessions with agent harnesses|a **project**: foundations → working state → agents over MCP or the `my
> L132: local MCP client — an AI assistant allowed to launch a small helper program on your machine, like

## 星数曲线

```mermaid
xychart-beta
    title "talirezun/the-curator 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 99 --> 109
    line [101, 102, 100, 103, 104, 105, 107, 108, 108]
```

2026-10-28 101 → 2026-11-30 108（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ef44a51746d3` · [字段定义](../../DATASET.md)*
