# tmseidel/ai-git-bot

⭐ 223 · Java · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tmseidel/ai-git-bot) · [官网](https://gitbot.eu) · 个人维护

**自托管 Git 仓库的 AI 工作流自动化平台：自动审查、测试与 issue 处理**

以 bot 形式嵌入 GitHub/GitLab/Gitea/Bitbucket/Azure DevOps 等平台，基于 PR、issue、@提及等 Git 事件触发工作流：PR 代码审查、CVE 影响分析（结合 Trivy/Grype/osv-scanner 扫描）、单元测试与 Playwright E2E 生成、issue 精炼与分派路由、issue 自动转 PR、冲突解决、文档与 i18n 同步。支持 Anthropic/OpenAI/Gemini 及本地 Ollama、llama.cpp 后端，代码与模型可保留在自有基础设施内，提供 Prometheus 指标与签名 Webhook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 种事件驱动工作流：PR 审查、测试生成、issue 路由、issue→PR 等
- CVE 影响分析：CI 扫描结果由 AI 判定可达性与缓解情况
- AI 提供商与 Git 平台可任意组合，支持本地 Ollama/llama.cpp
- 内置 Prometheus 指标端点与 HMAC 签名 Webhook

## 适用场景

- Gitea 自托管团队接入 AI 代码审查与测试生成
- 合规要求下源代码不出内网的 AI 自动化
- 自动分派与结构化 issue，减少 triage 开销
- issue 自动实现并提交 PR 的编码代理

## 场景标签

`工作流自动化` `代码审查` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L11: > **The self-hosted AI workflow automation platform for Git repositories.**
> L118: ## 🔌 Mix any AI provider with any Git platform
> L222: |**CVE Impact**|PR opened or updated, or `@bot cve-impact`|CI scans the PR head commit (Trivy, Grype, osv-scanner)

## 星数曲线

```mermaid
xychart-beta
    title "tmseidel/ai-git-bot 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 204 --> 224
    line [205, 206, 207, 209, 211, 212, 213, 214, 215, 217, 218, 219, 220, 222, 223, 223]
```

2026-12-02 205 → 2026-12-31 223（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8e492c2fc981` · [字段定义](../../DATASET.md)*
