# tornado-doc/tdoc

⭐ 115 · JavaScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/tornado-doc/tdoc) · [官网](https://tdoc.dev/) · 组织维护

**让 AI agent 起草、人评论、agent 修订的文档工作区**

tdoc 是面向人与 agent 协作的文档工作区：用户用提示词让 Claude Code 或 Codex 生成含文本、表格、图表的 HTML 文档，评审者在浏览器中针对句子/图片/图表添加线程化评论，agent 读取评论后生成新版本并逐条回复。支持公开/不公开/私有分享（默认发布到 tdoc.dev，可自托管到 Cloudflare/Vercel），保留每个版本，提供 MCP 与 Claude Code 插件，声明不采集客户端使用遥测。许可为 AGPL v3，另有商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提示词生成 HTML 文档，agent 依据文档内评论修订并报告变更
- 逐句/图评论，带线程与回复，版本保留
- 发布到 tdoc.dev 或自托管 Cloudflare/Vercel，支持公开/不公开/私有分享
- 无需 npm 依赖安装、Playwright 或 Chromium 即可常规使用

## 适用场景

- 让 agent 起草提案/报告/说明文档并按同事评论迭代
- 与异地评审者通过链接共享文档并收集意见
- 团队将 AI 起草的文档托管到自己的 Cloudflare/Vercel 账户

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: tdoc is an open-source document workspace for people and their agents. Create
> L14: visual HTML documents with Claude Code or Codex, share them for review, and let
> L19: - **Give feedback to your agent** — it reads comments, revises the document and reports what changed.

## 星数曲线

```mermaid
xychart-beta
    title "tornado-doc/tdoc 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 114 --> 116
    line [115, 115]
```

2026-12-30 115 → 2027-01-02 115（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `259492210920` · [字段定义](../../DATASET.md)*
