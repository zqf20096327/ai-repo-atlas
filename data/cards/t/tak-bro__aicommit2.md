# tak-bro/aicommit2

⭐ 532 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/tak-bro/aicommit2) · [官网](https://tak-bro.github.io/aicommit2/) · 个人维护

**多 AI 生成 Git/Jujutsu 提交信息的响应式 CLI**

aicommit2 是一个命令行工具，读取代码改动后调用 AI 生成提交信息，自动检测 Git、YADM、Jujutsu 三类仓库。响应式机制允许同时向多个 AI 发起请求并挑选结果；还提供提交前的 AI 代码审查、改写已有提交信息、prepare-commit-msg 钩子集成、自定义系统提示词模板，以及声称减少 30-60% token 用量的 diff 压缩。可通过 Homebrew、npm、Nix、源码安装。免责声明：项目与各 API 提供方无官方关联，用户需自行遵守 API 条款。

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

- 同时向多个 AI 发请求并选择提交信息
- 支持 Git、YADM、Jujutsu 仓库自动检测
- 兼容任何实现 OpenAI API 规范的服务
- 提交前的结构化 AI 代码审查

## 适用场景

- 每次 git commit 自动生成规范提交信息
- 在多个 AI 生成的候选提交信息中挑选
- 把生成逻辑接入 prepare-commit-msg 钩子

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L26: _aicommit2_ automatically generates commit messages using AI. It supports Git, YADM (Yet Another Dotfiles Manager),
> L31: - **Multi-AI Support**: Integrates with OpenAI, Anthropic Claude, Google Gemini, Mistral AI, Cohere, Groq, Ollama a

## 星数曲线

```mermaid
xychart-beta
    title "tak-bro/aicommit2 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 528 --> 534
    line [532, 531, 529, 530, 531, 532, 533, 533]
```

2026-11-18 532 → 2026-12-17 533（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4ec6539ca1bf` · [字段定义](../../DATASET.md)*
