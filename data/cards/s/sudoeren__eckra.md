# sudoeren/eckra

⭐ 12 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sudoeren/eckra) · [官网](https://www.npmjs.com/package/eckra) · 个人维护

**面向 Git 用户的 AI 提交信息与仓库管理 CLI 工具**

一个基于 Node.js 的交互式 Git 管理命令行工具：根据实际 diff 生成上下文相关的提交信息，将提交历史转为项目时间线，并把暂存、分支、stash、远程管理集成到一个仪表盘中。默认通过 Ollama 本地运行无需 API key，另支持 11 家云端 AI 提供商并可保存多套账号配置切换。提供五种提交信息格式选择、密钥泄露防护（发送前脱敏）、Git Graph 提交图，以及与 lazygit 的集成。PR、发布、changelog 等流程依赖 GitHub CLI（gh）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认配合 Ollama 本地运行，无需 API key
- 基于实际 diff 生成 AI 提交信息，支持 11 家提供商与多账号切换
- 密钥防护：API key/token 发送给 AI 前脱敏
- 提交历史生成项目时间线故事与 Git Graph 提交图

## 适用场景

- 用 AI 生成提交信息并完成 stage-commit-push 流程
- 从提交历史生成项目时间线与发布说明
- 在 lazygit 中调用 AI 提交流程
- 一个仪表盘管理分支、stash 与远程

## 场景标签

 · 领域:开发者工具/版本控制

## 证据(README 行号)

> L13: eckra is an interactive, AI-powered Git management tool. It writes context-aware commit messages, turns your commit
> L21: - **Works out of the box with Ollama**: no API key needed to start, cloud providers are optional
> L23: - **AI commit messages** based on your actual diff, with 11 AI providers (OpenAI, Anthropic, Gemini, DeepSeek, Amaz

## 星数曲线

```mermaid
xychart-beta
    title "sudoeren/eckra 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-02 12 → 2026-12-31 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `21a71e2e38b8` · [字段定义](../../DATASET.md)*
