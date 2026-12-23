# anthropics/anthropic-cli

⭐ 790 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/anthropics/anthropic-cli) · [官网](https://platform.claude.com/docs/en/api/sdks/cli) · 组织维护

**Claude 平台官方 CLI，在终端发送消息并管理 agents/sessions**

ant 是 Claude Platform 的官方命令行工具，把 Claude API 放入终端：发送消息、管理 agents 与 sessions、上传文件，并支持对所有 API 端点写脚本。提供多种接入路径：API key、Google Cloud 网关、AWS 网关、Microsoft Foundry 以及 Amazon Bedrock，各路径有独立的环境变量与凭据优先级规则，`ant auth status` 可查看当前生效凭据。安装通过 Homebrew 或 Go（需 1.22+），支持 macOS/Linux/Windows，Apache 2.0 许可（更早版本保留 MIT）。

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

- 官方 CLI，可脚本化调用每个 API 端点
- 支持 Google Cloud、AWS、Microsoft Foundry、Amazon Bedrock 多网关接入
- 支持 API key 经 stdin 管道传入与 secret manager 集成
- 结构化 flag 接受宽松 JSON 或 YAML

## 适用场景

- 在终端直接调用 Claude API 发送消息
- 用脚本批量管理 agents 与会话
- 在 Google Cloud/AWS/Bedrock 环境下接入 Claude

## 场景标签

 · 领域:开发者工具/LLM 接入

## 证据(README 行号)

> L1: # ant — Claude Platform CLI
> L6: `ant` is the official CLI for the Claude Platform. It puts the Claude API in your terminal — send messages, manage a
> L16: ### Installing with Homebrew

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6b739ce2021f` · [字段定义](../../DATASET.md)*
