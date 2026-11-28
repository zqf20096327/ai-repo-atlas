# talirezun/the-curator

⭐ 107 · JavaScript · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/talirezun/the-curator) · 个人维护

**本地知识引擎：文档变互联 wiki，供你与 agent 共用**

本地应用，把用户读过的 PDF、Markdown 与文本整理成互相链接的 Markdown wiki，存于自有 GitHub 仓库，可在 Obsidian 中阅读；同时为编码 agent 提供项目工作状态与基础文档，通过 MCP 桥或 my-curator 命令行供 Claude Desktop、Claude Code、Cursor 等本地 MCP 客户端读写，实现跨会话、模型与机器恢复上下文。提供 Windows/Mac 安装包，Linux 以本地服务器运行；需自备 AI 公司 API key（Gemini 有免费层）。MCP 桥为 stdio 子进程，浏览器端助手无法接入；保存机制为建议性而非强制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档摄取为交叉链接 wiki，新来源更新已有页面而非重复添加
- 三层上下文：个人 wiki、可选共享脑、agent 工作状态（Memory/Documents）
- 通过 MCP 桥与 my-curator CLI 向本地 agent 客户端提供上下文
- 纯 Markdown 存储，无专有数据库，数据留在自有 GitHub 私有仓库

## 适用场景

- 把长期阅读积累成可在 Obsidian 中浏览的个人知识库
- 让编码 agent 在新会话、新机器上恢复上一个会话的项目状态
- 团队或研究小组共建共享知识库

## 场景标签

`Agent 记忆` `知识库管理` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L18:  Build a second brain from what you read, share it with a team, and give it to your agents.
> L66: A local app that turns what you read into a compounding wiki, shares it with a cohort, and holds
> L107: before it can start — the state and the canonical documents — arrive in a single MCP call.

## 星数曲线

```mermaid
xychart-beta
    title "talirezun/the-curator 星数(近 9 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28"]
    y-axis "stars" 99 --> 108
    line [100, 101, 102, 100, 103, 104, 105, 107, 107]
```

2026-10-26 100 → 2026-11-28 107（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7c2bafbe96c1` · [字段定义](../../DATASET.md)*
