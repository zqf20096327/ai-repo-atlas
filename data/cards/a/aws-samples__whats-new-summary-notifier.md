# aws-samples/whats-new-summary-notifier

⭐ 50 · TypeScript · MIT-0 · 推送 2026-12-02 · [GitHub](https://github.com/aws-samples/whats-new-summary-notifier) · 组织维护

**AWS 官方示例：多语言摘要 AWS What's New 并推送 Slack/Teams**

aws-samples 提供的生成式 AI 示例应用：检测 AWS What's New 等网页文章更新后，用 LLM 将内容摘要为多语言，并通过 Webhook 推送到 Slack、Microsoft Teams 或 Google Chat（预览）。部署方式为 CloudShell 中 git clone 后运行 deploy.sh，经 AWS CodeBuild 自动部署，含交互式向导选择通知目标、摘要语言与 Webhook URL；另提供本地管理控制台（npm run dev:console）用于管理部署、更新配置与监控构建。部署依赖 AWS 账户，手动部署需 Node.js 22+、Docker 与 AWS CDK CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多语言摘要 AWS What's New 及其他网页文章
- 支持 Slack、Microsoft Teams、Google Chat（预览）Webhook 投递
- CloudShell 一键 deploy.sh 向导式部署，CodeBuild 自动构建
- 提供本地管理控制台管理部署与监控构建

## 适用场景

- 让团队在 Slack/Teams 中及时收到 AWS 新功能的多语言摘要
- 跟踪 AWS What's New 更新的自动化通知
- 多租户配置的摘要推送部署

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Whats New Summary Notifier** is a sample implementation of a generative AI application that summarizes the content
> L16: - AWS Account with CloudShell access

## 星数曲线

```mermaid
xychart-beta
    title "aws-samples/whats-new-summary-notifier 星数(近 2 点)"
    x-axis ["2026-10-31", "2026-12-03"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-10-31 50 → 2026-12-03 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `cc396d41bad2` · [字段定义](../../DATASET.md)*
