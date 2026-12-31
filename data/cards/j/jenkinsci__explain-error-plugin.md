# jenkinsci/explain-error-plugin

⭐ 46 · Java · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jenkinsci/explain-error-plugin) · [官网](https://plugins.jenkins.io/explain-error/) · 组织维护

**Jenkins 插件：用 AI 解释失败构建的原因与修法**

面向 Jenkins 用户的构建失败解释插件：读取失败步骤的日志（默认最多 200 行），调用用户配置的 AI 生成根因、修复步骤与预防建议，并显示在构建页。提供解释按钮、面向编码代理的失败上下文复制（无需 AI provider）、explainError() Pipeline 步骤、自动解释（每小时默认最多 30 次）、Folder 级配置、请求配额与密钥脱敏。实验性功能支持向 GitHub/GitLab/Bitbucket 提交 AI 修复 PR。要求 Jenkins 2.528.3+。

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

- 十二种 AI provider 接入，含自托管与网关（LiteLLM、OpenWebUI 等）
- Copy for AI agent：无需 provider 即可生成面向编码代理的失败报告，密钥脱敏
- explainError() Pipeline 步骤与自动解释，支持结构化返回与 REST API
- AI auto-fix（实验性）：生成修复提交并开 PR，不自动合并

## 适用场景

- CI 构建失败后快速定位根因，免去翻长日志
- 把失败上下文粘贴给 Claude Code/Codex 让其自动修复
- 团队按文件夹配置各自的 provider、语言与提示
- 自动解释每个失败构建并通过通知/配额管控成本

## 场景标签

 · 领域:CI/CD 开发运维工具

## 证据(README 行号)

> L7: Explain Error turns a failed Jenkins build into a short explanation: what broke, why, and how to fix it. It reads th
> L25: - **Twelve AI providers**: Anthropic (Claude), AWS Bedrock, Azure OpenAI, Custom Okta AI, DeepSeek, Google Gemini,
> L41: 1. Install **Explain Error** from **Manage Jenkins → Plugins → Available plugins**. Without internet access, downlo

## 星数曲线

```mermaid
xychart-beta
    title "jenkinsci/explain-error-plugin 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-02 46 → 2026-12-31 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b625552b94b2` · [字段定义](../../DATASET.md)*
