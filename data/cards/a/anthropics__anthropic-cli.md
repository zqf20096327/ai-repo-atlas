# anthropics/anthropic-cli

⭐ 790 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/anthropics/anthropic-cli) · [官网](https://platform.claude.com/docs/en/api/sdks/cli) · 组织维护

**面向 Claude API 用户的官方终端命令行工具**

Anthropic 官方提供的 Claude 平台 CLI，将 Claude API 带入终端：发送消息、管理 agent 与会话、上传文件，并支持对全部 API 端点编写脚本。除直连 API key 外，分别提供 Google Cloud、AWS、Microsoft Foundry 与 Amazon Bedrock 四条网关接入路径，各自定义凭据选择与优先级规则，凭据可通过 secret manager 管道传入。经 Homebrew 或 go install 安装，支持 macOS/Linux/Windows，采用 Apache-2.0 许可（历史版本保留 MIT）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖全部 API 端点：消息、agent、会话、文件、脚本化调用
- 四种云网关接入：Google Cloud、AWS、Microsoft Foundry、Amazon Bedrock
- 凭据支持 API key、auth token、--profile 及标准输入管道传入
- 结构化 flag 接受宽松 JSON 或 YAML

## 适用场景

- 在终端或脚本中调用 Claude API 发送消息
- 通过 AWS/Google Cloud/Foundry 凭据网关管理 Claude 资源
- 在 Amazon Bedrock 上管理 agent 与 memory store

## 场景标签

 · 领域:LLM 基础设施/开发者工具

## 证据(README 行号)

> L6: `ant` is the official CLI for the Claude Platform. It puts the Claude API in your terminal — send messages, manage a
> L81: The same settings are available as `--google-cloud-project`, `--google-cloud-workspace-id` and `--google-cloud-loca

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/anthropic-cli 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 733 --> 795
    line [738, 740, 744, 745, 748, 750, 752, 753, 754, 759, 760, 763, 764, 766, 768, 771, 772, 775, 780, 782, 784, 787, 789, 790]
```

2026-11-24 738 → 2026-12-23 790（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `975b232d1eca` · [字段定义](../../DATASET.md)*
