# jenkinsci/explain-error-plugin

⭐ 46 · Java · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jenkinsci/explain-error-plugin) · [官网](https://plugins.jenkins.io/explain-error/) · 组织维护

**Jenkins 插件：用 AI 解释构建失败原因与修复方法**

面向 Jenkins 用户的失败构建解释插件：读取失败步骤的日志（默认最多 200 行，可按模式过滤），发送给用户配置的 AI 提供商，在控制台页、Stages 页和构建页展示根因、摘要与修复步骤。提供 explainError() Pipeline 步骤返回文本或结构化字段，支持全局自动解释（每小时上限 30 次请求、并发 2、相同失败复用结果），发送前对密钥做掩码替换。要求 Jenkins 2.528.3 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个 AI 提供商接入，含自托管模型与公司网关
- explainError() Pipeline 步骤返回文本或结构化 map
- 发送日志前掩码 tokens/keys/passwords 为 [REDACTED]
- 实验性 AI auto-fix：在 GitHub/GitLab/Bitbucket 开 PR 提议修复

## 适用场景

- 失败构建后一键查看根因与修复步骤，省去翻长日志
- Pipeline 中在 post failure 阶段自动生成解释用于通知路由
- 自动解释每个失败构建并控制提供商调用成本
- 让 AI 生成修复分支并提 PR 供人工评审

## 场景标签

 · 领域:开发工具/CI/CD

## 证据(README 行号)

> L7: Explain Error turns a failed Jenkins build into a short explanation: what broke, why, and how to fix it. It reads th
> L22: - **Twelve AI providers**: Anthropic (Claude), AWS Bedrock, Azure OpenAI, Custom Okta AI, DeepSeek, Google Gemini,
> L33: Requirements: Jenkins 2.528.3 or newer, and an AI provider you can reach from the controller.

## 星数曲线

```mermaid
xychart-beta
    title "jenkinsci/explain-error-plugin 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-23 46 → 2026-12-22 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `875b50ef1917` · [字段定义](../../DATASET.md)*
