# anthropics/anthropic-cli

⭐ 784 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/anthropics/anthropic-cli) · [官网](https://platform.claude.com/docs/en/api/sdks/cli) · 组织维护

**Claude 平台官方命令行工具：终端内调用全部 API**

anthropics 发布的官方 CLI，将 Claude API 接入终端：发送消息、管理 agent 与会话、上传文件，并可脚本化调用全部 API 端点。支持四种接入通道：Claude Console API key、Google Cloud 网关、AWS 上的 Claude Platform、Microsoft Foundry，以及 Amazon Bedrock（含 beta:bedrock 专属命令）。结构化参数接受宽松 JSON/YAML；密钥可经 stdin 从密钥管理器传入。Homebrew 或 Go 安装，需 Go 1.22+。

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

- 官方 CLI，可脚本化调用全部 Claude API 端点
- 四种云端接入通道：API key/Google Cloud/AWS/Foundry
- Amazon Bedrock 支持及 beta:bedrock:agents/sessions 命令
- 密钥支持 stdin 管道传入与多凭证优先级规则

## 适用场景

- 在终端和脚本中直接调用 Claude API 发送消息
- 企业通过 Google Cloud/AWS/Foundry 网关接入 Claude
- 在 Amazon Bedrock 上管理 agent 与会话

## 场景标签

 · 领域:LLM 基础设施/开发者工具

## 证据(README 行号)

> L6: `ant` is the official CLI for the Claude Platform. It puts the Claude API in your terminal — send messages, manage a
> L118: ### Amazon Bedrock

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/anthropic-cli 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 727 --> 787
    line [732, 733, 734, 738, 740, 744, 745, 748, 750, 752, 753, 754, 759, 760, 763, 764, 766, 768, 771, 772, 775, 780, 782]
```

2026-11-20 732 → 2026-12-19 782（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c754afbc383b` · [字段定义](../../DATASET.md)*
