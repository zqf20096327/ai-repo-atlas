# tak-bro/aicommit2

⭐ 532 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tak-bro/aicommit2) · [官网](https://tak-bro.github.io/aicommit2/) · 个人维护

**用多个 AI 为 Git/Jujutsu 生成提交信息的 CLI**

一个响应式命令行工具，读取暂存差异并调用多个 AI 服务自动生成提交信息，支持 Git、YADM 与 Jujutsu 三类仓库的自动检测。可同时向多个 AI 发请求并从结果中选择，提供提交前结构化代码审查、已有提交信息改写、prepare-commit-msg 钩子集成、自定义系统提示模板与差异压缩（降低 30-60% token 用量）。安装途径包括 Homebrew、npm、Nix 与源码。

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

- 同时请求多个 AI 并择优选择提交信息
- 支持 Git、YADM、Jujutsu 仓库自动检测
- 提交前 AI 结构化代码审查（含严重级别）
- prepare-commit-msg 钩子集成与差异压缩

## 适用场景

- 写代码时懒得手写 commit message，一键生成
- 同时比较多个 AI 给出的提交信息并择优
- 把生成流程接入 Git 钩子或 LazyGit 工作流
- 管理 dotfiles（YADM）或使用 Jujutsu 时生成提交信息

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L4:  A Reactive CLI that generates commit messages for Git, YADM, and Jujutsu with Ollama, ChatGPT, Gemini, Claude, Mist
> L31: - **Multi-AI Support**: Integrates with OpenAI, Anthropic Claude, Google Gemini, Mistral AI, Cohere, Groq, Ollama a

## 星数曲线

```mermaid
xychart-beta
    title "tak-bro/aicommit2 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 529 --> 534
    line [530, 531, 532, 533, 532, 531, 532, 533, 532, 532]
```

2026-12-03 530 → 2027-01-02 532（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b1fca254ac4e` · [字段定义](../../DATASET.md)*
