# Ubik42/OpencodeSrcChineseDoc

⭐ 28 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Ubik42/OpencodeSrcChineseDoc) · 个人维护 · 中文 README

**为读懂 OpenCode 源码的开发者提供逐模块中文讲解文档**

对开源终端 AI 编程助手 OpenCode 的 src 源码做中文讲解的文档仓库：主 README 提供核心概念、架构全景图、目录职责表、opencode run 完整调用链与术语表，36 个模块子目录（session/tool/provider/agent/permission/mcp/acp/lsp 等）各带一份中文 README，另附 PromptContent.md 讲解系统提示词、对话历史与工具定义的拼装流程。仓库内含 2026 年 1 月的 OpenCode 源码快照供对照阅读，快照之后上游改动未同步；讲解文档由 Claude Opus 4.5 生成，中文部分以 MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个模块子目录各配一份中文 README，含职责、关键文件、代码示例
- PromptContent.md 追踪提示词注入与拼装全流程
- 提供 opencode run 一次调用的完整链路讲解与术语表
- 内嵌 OpenCode 源码快照便于对照阅读

## 适用场景

- 想读懂 OpenCode 源码并做二次开发的开发者
- 刚接触终端 AI 工具开发、想理解 coding agent 架构的读者
- 想了解提示词如何组装发给模型的开发者

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: 逐目录讲解开源终端 AI 编程助手 OpenCode 的 `src` 源码：会话、工具、Provider、Agent、权限、MCP、ACP、LSP 等模块各有一份中文 README，适合想读懂或二次开发 AI coding agen
> L13: - **PromptContent.md**：提示词注入流程——系统提示词、对话历史和工具定义如何拼成最终发给模型的内容。
> L31: - 文档由 Claude Opus 4.5 生成。

## 星数曲线

```mermaid
xychart-beta
    title "Ubik42/OpencodeSrcChineseDoc 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-12-10 26 → 2027-01-01 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ded46c9b8ac6` · [字段定义](../../DATASET.md)*
