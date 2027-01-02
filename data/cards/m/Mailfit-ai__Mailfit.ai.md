# Mailfit-ai/Mailfit.ai

⭐ 8 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Mailfit-ai/Mailfit.ai) · [官网](https://mailfit.ai) · 组织维护

**面向团队的自托管 AI 邮件工具：按读者分组生成个性化邮件**

Mailfit 是自托管的 AI 邮件与 newsletter 工具：读取联系人及接入的数据（Stripe、HubSpot、CRM 等），将联系人分组成读者群，由 AI 为每组生成一版邮件，覆盖 newsletter、工作流和事务性邮件三类。本身不运行发送服务器，作为已有发送工具之上的一层，通过 Amazon SES、Resend 或 Brevo/Mailchimp 等发送。支持任意 OpenAI 兼容服务、OpenRouter、Anthropic，无 key 时有演示模式可离线探索。Source-available 许可：可用含商用，禁止转售或托管转售，邮件保留署名提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按读者分组为每组生成一版邮件内容
- 作为发送工具之上的层，支持 SES/Resend 及多家发送工具连接器
- 支持 OpenAI 兼容服务、OpenRouter、Anthropic 及离线演示模式
- 提供公共 REST API 与 MCP 服务器

## 适用场景

- 自托管管理 newsletter 并按人群分组个性化内容
- 基于支付/产品使用/CRM 数据触发工作流邮件
- 通过 API 或 MCP 在产品中发送事务性邮件

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L3: Mailfit is an AI newsletter and AI email tool: it writes one version of every email for each group of readers. It
> L15: Mailfit is a layer on top of the tools you already send with: it runs no sending server of its own.
> L112: |Any OpenAI-compatible service (OpenAI, Mistral, Ollama, LM Studio...)|base address, model, key|

## 星数曲线

```mermaid
xychart-beta
    title "Mailfit-ai/Mailfit.ai 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2027-01-01 7 → 2027-01-02 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2f332ce90778` · [字段定义](../../DATASET.md)*
