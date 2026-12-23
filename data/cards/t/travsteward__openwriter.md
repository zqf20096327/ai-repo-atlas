# travsteward/openwriter

⭐ 37 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/travsteward/openwriter) · [官网](https://openwriter.io) · 个人维护

**让 agent 起草、人工逐项审阅并发布内容的 Markdown 编辑器**

OpenWriter 是一个本地运行的 Markdown 写作与发布工具，编辑器本身不内置 agent，而是通过 MCP 连接 Claude Code、Codex、Cursor、OpenCode 等 agent，由 agent 起草与修改，所有改动以插入/重写/删除的提案形式呈现，用户逐项接受或拒绝后发布到站点、邮件订阅、X 与 LinkedIn。文档以纯 Markdown 文件存储，支持 GitHub 双向同步、多格式导出、版本快照、付费订阅（经用户自己的 Stripe 账户，平台抽成 5%）与图书手稿管理。提供 npx 安装与浏览器版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 每次编辑以提案呈现，用户用 j/k/a/r 逐项审阅接受或拒绝
- 通过 MCP 协议接入 Claude Code、Codex、Cursor、OpenCode 等 agent，不自带 agent
- 文档为本地纯 Markdown 文件，无数据库无专有格式，支持 GitHub 双向同步
- 一站式发布到站点、邮件订阅（≤2500 订阅者免费）、X、LinkedIn，支持 EPUB/Word 导出

## 适用场景

- 让 agent 按我的文风起草文章，逐条审阅修改后发布到博客
- 管理付费订阅通讯并向读者收会员费
- 把笔记整理成书稿并导出 EPUB 或 Word
- 把成稿改写成 X 推文串或 LinkedIn 帖子并排期发布

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L99: OpenWriter doesn't ship its own agent. It works with Claude Code, Claude Desktop, Codex, Cursor, OpenCode and any o
> L56: Every edit the agent makes arrives as a proposal: green for insertions, blue for rewrites, red for deletions. Accep

## 星数曲线

```mermaid
xychart-beta
    title "travsteward/openwriter 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-18", "2026-12-23"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-24 36 → 2026-12-23 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `984980dfa959` · [字段定义](../../DATASET.md)*
