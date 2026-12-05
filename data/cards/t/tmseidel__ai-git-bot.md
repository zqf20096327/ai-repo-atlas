# tmseidel/ai-git-bot

⭐ 207 · Java · MIT · 推送 2026-12-04 · [GitHub](https://github.com/tmseidel/ai-git-bot) · [官网](https://gitbot.eu) · 个人维护

**自托管 Git 平台 AI 工作流自动化平台**

部署在自有基础设施中的机器人服务，接入 Gitea、GitHub、GitLab、Bitbucket Cloud、Azure DevOps 等平台，在 PR 与 issue 事件上运行工作流：PR 审查、CVE 影响分析（结合 Trivy/Grype/osv-scanner 扫描报告）、单元与 Playwright E2E 测试生成、issue 结构化与分派、issue 转实现 PR、文档与 i18n 同步。AI 提供方可选 Anthropic、OpenAI、Gemini 或本地 Ollama/llama.cpp，支持内网私有部署；内置 Prometheus 指标端点与 HMAC 签名 webhook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PR 审查、CVE 影响判定、测试生成等 12 类可配置工作流
- 支持本地 Ollama 与 llama.cpp，代码不出内网
- 支持 Gitea 等 6 种 Git 平台，事件触发、平台内直接回复
- 内置 Prometheus 指标与签名 webhook

## 适用场景

- 在 Gitea 上获得 AI 代码审查与测试生成能力
- 合规要求下用本地模型处理私有仓库代码
- 自动分派与结构化新 issue
- PR 变更后自动同步 README 与翻译文件

## 场景标签

`代码审查` `代码生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: > **The self-hosted AI workflow automation platform for Git repositories.**
> L117: ## 🔌 Mix any AI provider with any Git platform
> L376: docker run -p 8080:8080 tmseidel/ai-git-bot:latest

## 星数曲线

```mermaid
xychart-beta
    title "tmseidel/ai-git-bot 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-21", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 189 --> 208
    line [195, 190, 196, 197, 198, 199, 202, 203, 205, 206, 207, 207]
```

2026-11-02 195 → 2026-12-05 207（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2c06128e58c8` · [字段定义](../../DATASET.md)*
