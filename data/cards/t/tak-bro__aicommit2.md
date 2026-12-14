# tak-bro/aicommit2

⭐ 533 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/tak-bro/aicommit2) · [官网](https://www.npmjs.com/package/aicommit2) · 个人维护

**为 Git/Jujutsu 提交自动生成 AI 提交信息的 CLI**

一个命令行工具：读取 git diff（或 yadm/jj 仓库的变更），发送给用户配置的 AI 服务，返回并让用户挑选提交信息后完成提交。支持 Git、YADM、Jujutsu 三种版本控制系统并自动检测；可同时向多个 AI 发起请求择优，可配置任意 OpenAI 兼容 API，可自定义系统提示词，支持 prepare-commit-msg hook、提交前 AI 代码审查与已有提交的信息重写。安装需 Node.js v18+、Git 2.13+，且至少配置一个 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时请求多个 AI 并生成多条候选提交信息供选择
- 支持 Git/YADM/Jujutsu 三种仓库的自动检测与 hook 集成
- 支持任意 OpenAI API 规范兼容服务作为后端
- 智能 diff 压缩减少 30-60% token 用量

## 适用场景

- 写完代码后快速生成规范格式的提交信息
- 管理 dotfiles 的 YADM 仓库提交信息生成
- 用 Jujutsu 仓库时自动生成 describe 信息
- 提交前让 AI 做带严重级别的代码审查

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L26: _aicommit2_ automatically generates commit messages using AI. It supports Git, YADM (Yet Another Dotfiles Manager),
> L31: - **Multi-AI Support**: Integrates with OpenAI, Anthropic Claude, Google Gemini, Mistral AI, Cohere, Groq, Ollama a
> L184: This CLI tool runs `git diff` to grab all your latest code changes, sends them to configured AI, then returns the 

## 星数曲线

```mermaid
xychart-beta
    title "tak-bro/aicommit2 星数(近 9 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 528 --> 534
    line [533, 532, 531, 529, 530, 531, 532, 533, 533]
```

2026-11-15 533 → 2026-12-14 533（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `c92c89eea74e` · [字段定义](../../DATASET.md)*
