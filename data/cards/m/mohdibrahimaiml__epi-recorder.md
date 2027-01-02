# mohdibrahimaiml/epi-recorder

⭐ 29 · HTML · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/mohdibrahimaiml/epi-recorder) · [官网](https://epilabs.org/) · 个人维护

**给 AI 代理决策生成可离线验证的签名审计文件**

Python 库与 CLI：记录 AI 代理看到的输入、工具调用、模型版本与人工审批，将每次决策封装为带 SHA-256 与 Ed25519 签名的 `.epi` 文件，支持可选 RFC 3161 时间戳，接收方可在无账户、无网络条件下用 `epi verify` 校验。默认按模式脱敏 API key、令牌、证件号等。基础记录/封装/校验为 Apache-2.0 开源；审批、云托管与企业网关为付费产品。需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次决策生成一个签名 `.epi` 文件（SHA-256 + Ed25519，可选 RFC 3161 时间戳）
- 离线校验：`epi verify` 不需账户、许可证、服务器或网络
- 默认按模式脱敏 API key、token、证件与银行卡等字段
- 提供 MCP 服务器（5 个工具）与 OpenAI/Anthropic/LangChain 集成

## 适用场景

- 向客户或审计方提交可独立离线验证的 AI 决策证据
- 金融、保险等场景记录模型输入输出与人工审批链
- 为失败的 pytest 用例自动留档 `.epi` 证据文件
- 通过 MCP 客户端（如 Claude Desktop）封装与校验记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: Record what an AI agent saw, decided, and why — inputs, tool calls, model version (OpenAI, Anthropic, LangChain, MCP
> L44: your own dashboard is what a reviewer trusts least. EPI answers with **one file per decision** that
> L122: This is the path your customer, auditor or examiner takes. It needs no account, no licence and no

## 星数曲线

```mermaid
xychart-beta
    title "mohdibrahimaiml/epi-recorder 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-03 29 → 2027-01-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5c89f4d29759` · [字段定义](../../DATASET.md)*
