# di-sukharev/opencommit

⭐ 7,563 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/di-sukharev/opencommit) · [官网](https://www.npmjs.com/package/opencommit) · 个人维护

**为开发者用 LLM 自动生成 git 提交信息的 CLI 工具**

OpenCommit 是一个以 `oco` 命令运行的 CLI 工具，读取暂存的 git 变更并调用 LLM 生成符合 Conventional Commit 规范的提交信息，支持 GitMoji、多语言 locale、描述后缀等可配置项，也可通过 prepare-commit-msg 钩子使用。支持多 provider：openai（默认）、anthropic、azure、ollama、llamacpp、gemini、groq、mistral、deepseek、openrouter 等，以及任意 OpenAI 兼容网关；可切换 @commitlint 提示模块。API key 本地存储于 ~/.opencommit；克隆仓库中的 .env 会被忽略以防恶意配置。通过 npm 全局安装，要求 Node 环境。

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

- `oco` 一条命令为暂存变更生成提交信息
- 支持多 LLM provider 与 OpenAI 兼容网关自定义 URL
- 支持 Ollama 与 llama.cpp 本地模型（含远程端点与超时配置）
- GitMoji、多语言、@commitlint 提示模块均可配置

## 适用场景

- 为暂存的 git 变更快速生成规范提交信息
- 用本地 Ollama/llama.cpp 模型离线生成提交信息
- 团队按自定义 commitlint 规则生成提交信息

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  Auto-generate meaningful commits in a second
> L36: You can call OpenCommit with `oco` command to generate a commit message for your staged changes:
> L166: OCO_AI_PROVIDER=<openai (default), anthropic, azure, ollama, llamacpp, mlx, gemini, flowise, groq, mistral, deepse

## 星数曲线

```mermaid
xychart-beta
    title "di-sukharev/opencommit 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7552 --> 7562
    line [7554, 7553, 7556, 7557, 7558, 7557, 7558, 7557, 7558, 7557, 7556, 7557, 7555, 7556, 7557, 7560, 7561, 7560, 7560]
```

2026-12-04 7,554 → 2027-01-02 7,560（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `67ccf34bcb91` · [字段定义](../../DATASET.md)*
