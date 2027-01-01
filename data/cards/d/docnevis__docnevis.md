# docnevis/docnevis

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/docnevis/docnevis) · [官网](https://docnevis.dev) · 个人维护

**为开发者检测文档漂移并生成修复 PR 的工具**

在每次 pull request 上检测代码变更导致过时的文档位置，并在合并后自动开一个修复文档的 PR，由人工审查合并。表格与列表从代码重建，句子做小规模 AI 编辑且每条事实、名称和链接必须能在代码中找到对应，以此约束生成内容。支持 Markdown、reStructuredText、AsciiDoc，可管理另一仓库中的文档；还可从同一事实源生成 AGENTS.md、llms.txt 等面向 AI agent 的文档。安装脚本在 Linux/Windows 无需 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐 PR 检测文档漂移并在对应行报告
- 生成的每条事实/名称/链接须存在于代码中
- 支持 Claude、OpenAI 兼容服务及 Ollama 本地模型
- 从同一事实源生成 AGENTS.md、llms.txt、模块上下文卡片

## 适用场景

- 代码 PR 忘记更新文档时自动发现并补上
- 让 CLI 新增命令自动同步进 README 功能列表
- 为私有代码用本地模型生成文档修复
- 维护 AGENTS.md/llms.txt 等 agent 文档

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: - **Fixes it.** Tables and lists are rebuilt from the code; sentences get small AI edits that
> L14:  writes must exist in the code.
> L17: - **Any language, any model.** No parsers to maintain per language. Claude, any

## 星数曲线

```mermaid
xychart-beta
    title "docnevis/docnevis 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3aba99e238f0` · [字段定义](../../DATASET.md)*
