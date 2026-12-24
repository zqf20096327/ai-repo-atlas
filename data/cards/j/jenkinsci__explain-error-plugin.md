# jenkinsci/explain-error-plugin

⭐ 46 · Java · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jenkinsci/explain-error-plugin) · [官网](https://plugins.jenkins.io/explain-error/) · 组织维护

**Jenkins 插件：用 AI 解释构建失败的原因与修复方法**

Jenkins 插件，读取失败构建步骤的日志，发送给用户选定的 AI 提供商，在控制台页、构建页与 Stages 页展示解释（根因、摘要、修复步骤）。支持 explainError() Pipeline 步骤、自动解释失败构建（每小时与并发限额）、发送前掩码密钥、文件夹级配置、请求配额与用量统计，以及实验性的 AI 自动修复 PR。需 Jenkins 2.528.3+ 与可访问的 AI 提供商；"Copy for AI agent" 功能无需任何提供商即可使用。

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

- 支持 12 家 AI 提供商，含私有端点与自托管模型
- 发送前对日志中的密钥做掩码并提供预览
- explainError() 步骤返回文本或字段映射，可经 REST API 获取
- AI auto-fix 可在 GitHub/GitLab/Bitbucket 开出修复 PR（实验性）

## 适用场景

- 失败构建后一键获取根因解释，不必翻长日志
- 自动解释每次失败构建并推送到通知
- 把格式化后的失败上下文粘贴给 Claude Code/Codex 等编码代理修复
- 多团队按文件夹使用各自的提供商与语言设置

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: Explain Error turns a failed Jenkins build into a short explanation: what broke, why, and how to fix it. It reads th
> L8: log of the step that failed, asks the AI provider you choose, and shows the answer on the build, so nobody has to di
> L25: - **Twelve AI providers**: Anthropic (Claude), AWS Bedrock, Azure OpenAI, Custom Okta AI, DeepSeek, Google Gemini,

## 星数曲线

```mermaid
xychart-beta
    title "jenkinsci/explain-error-plugin 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-25 46 → 2026-12-24 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d873a731eedd` · [字段定义](../../DATASET.md)*
