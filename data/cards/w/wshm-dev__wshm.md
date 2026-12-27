# wshm-dev/wshm

⭐ 99 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/wshm-dev/wshm) · [官网](https://wshm.dev) · 组织维护

**自托管仓库 Agent：自动化 issue 分诊、PR 审查与合并队列**

单个 Rust 二进制的自托管仓库代理，面向使用 GitHub、GitLab、Gitea、Azure DevOps 的团队。提供 AI issue 分诊（分类+自动打标签+置信度）、PR 风险分析、逐行代码审查、从 issue 生成修复 PR、评分合并队列与自动合并、PR 健康检测、报告与变更日志生成等。接口含 CLI、TUI、daemon 与嵌入式 Svelte Web 面板；数据存本地 SQLite，数据不经 SaaS。开源版 Apache-2.0，另有企业版 wshm-pro 提供 PostgreSQL 多副本、Vault 密钥、对象存储导出等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制自托管：issue 分诊、PR 风险分析、合并队列、自动修复、工作流自动化
- 35+ AI 提供商可插拔，含 Claude 订阅 OAuth 登录与 Ollama/llama.cpp 本地模型离线运行
- 四种接口：CLI、TUI、常驻 daemon、嵌入式 Svelte Web 面板
- 支持 GitHub/GitLab/Gitea/Azure DevOps 四种 Git 托管平台

## 适用场景

- 自动给新 issue 分类打标签，减少积压分诊工作
- 用风险评分和审查清单辅助判断 PR 能否合并
- 从 issue 描述自动生成修复草稿 PR
- 把合并队列、健康报告和通知沉淀在自己托管的环境中

## 场景标签

`工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Five tools in one binary.** AI code review, merge queue, issue auto-fix, workflow automation, and triage — all in 
> L9: Works with GitHub, GitLab, Gitea, and Azure DevOps. Plug in Claude Max, OpenAI, or a local Ollama — your call. Your 
> L98: - **Any API provider** — Anthropic, OpenAI, Google, Mistral, Groq, DeepSeek, xAI, OpenRouter, Azure, Bedrock, Huggi

## 星数曲线

```mermaid
xychart-beta
    title "wshm-dev/wshm 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-27"]
    y-axis "stars" 94 --> 100
    line [95, 96, 97, 98, 97, 98, 99, 99]
```

2026-11-28 95 → 2026-12-27 99（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `48a0cc9a3773` · [字段定义](../../DATASET.md)*
