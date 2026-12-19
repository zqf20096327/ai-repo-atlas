# vivan1211/opengp

⭐ 10 · TypeScript · AGPL-3.0 · 推送 2026-08-11 · [GitHub](https://github.com/vivan1211/opengp) · 个人维护

**面向私募股权机构的自托管 AI 情报平台**

多租户自托管平台，为私募股权公司、基金管理人和家族办公室提供基于数据室文档的带引用 RAG 问答、投资组合分析（MOIC/IRR/DPI 指标与图表生成）、沙箱中编写运行代码的 Model Builder、会议转录与实时问答、LP 邮件草稿回复等。所有组件以 Terraform 部署到用户自己的 AWS 账户，文档解析/嵌入/重排走 Amazon Bedrock，支持按工作区自带模型密钥。AGPL-3.0 许可，原作者已停止积极开发，接受 issue/PR 与接管者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 带可点击引用的 RAG 问答，每个数字链接到原文段落
- Model Builder：沙箱内写并运行真实代码，产出可编辑 Excel 模型
- 全栈 Terraform（约 77 个资源）部署到自有 AWS 账户
- 多租户白标：行级安全隔离、TOTP MFA、KMS 加密与 CloudTrail 审计

## 适用场景

- 在自有云环境对数据室文档做带出处的问答与尽调
- 为 LP 邮件生成带引用的草稿回复
- 用自然语言生成投资组合情景分析模型

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **OpenGP** is a self-hosted, multi-tenant intelligence platform for private-equity firms, fund
> L12: - **Cited AI chat (RAG)** — ask questions across your data room and portfolio; every figure links
> L18: - **Model Builder** — describe an analysis ("model portfolio MOIC if sector weights shift") and

## 星数曲线

```mermaid
xychart-beta
    title "vivan1211/opengp 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5e9fc6f045ac` · [字段定义](../../DATASET.md)*
