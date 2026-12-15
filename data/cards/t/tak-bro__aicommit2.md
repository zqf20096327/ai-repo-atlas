# tak-bro/aicommit2

⭐ 533 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/tak-bro/aicommit2) · [官网](https://tak-bro.github.io/aicommit2/) · 个人维护

**为 Git/Jujutsu 仓库用多 AI 生成 commit 消息的 CLI**

命令行工具，自动为 Git、YADM、Jujutsu 仓库生成提交消息，支持自动检测仓库类型。可同时向多个 AI 发起请求并从中选取消息，支持 OpenAI API 兼容服务、prepare-commit-msg 钩子集成、已有提交消息改写、提交前结构化代码审查（含严重级别）、自定义系统提示模板与 diff 压缩（README 称可减少 30-60% token 用量）。提供 Homebrew、npm、Nix、源码等多种安装方式，配套文档站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时向多个 AI 请求并选取提交消息（Reactive CLI）
- 支持 Git、YADM、Jujutsu 仓库自动检测
- 可作为 prepare-commit-msg 钩子集成
- diff 压缩以降低 token 用量，附带 AI 代码审查

## 适用场景

- 日常提交时自动生成规范的 commit message
- 改写已有提交的消息
- 提交前让 AI 做结构化代码审查
- 在 LazyGit 等工作流中集成提交消息生成

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L26: _aicommit2_ automatically generates commit messages using AI. It supports Git, YADM (Yet Another Dotfiles Manager),
> L31: - **Multi-AI Support**: Integrates with OpenAI, Anthropic Claude, Google Gemini, Mistral AI, Cohere, Groq, Ollama a
> L33: - **Reactive CLI**: Enables simultaneous requests to multiple AIs and selection of the best commit message

## 星数曲线

```mermaid
xychart-beta
    title "tak-bro/aicommit2 星数(近 9 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15"]
    y-axis "stars" 528 --> 534
    line [533, 532, 531, 529, 530, 531, 532, 533, 533]
```

2026-11-16 533 → 2026-12-15 533（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `464bb5b412f8` · [字段定义](../../DATASET.md)*
