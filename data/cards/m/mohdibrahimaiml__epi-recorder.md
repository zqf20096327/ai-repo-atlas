# mohdibrahimaiml/epi-recorder

⭐ 29 · HTML · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/mohdibrahimaiml/epi-recorder) · [官网](https://epilabs.org/) · 个人维护

**为 AI agent 决策生成可离线验证的签名决策记录文件**

记录 AI agent 的每次决策上下文——输入、工具调用、模型版本与人工审批——并封存为经 SHA-256 哈希与 Ed25519 签名的 .epi 文件，客户与审计方可离线核验完整性、签名与步骤链，无需账号、服务器或网络。提供 Python SDK 与 CLI（record/verify/view/analyze），默认模式无需 API key；支持 OpenAI、Anthropic、LangChain 等框架集成，可作 MCP 服务器在 Claude Desktop、Cursor、VS Code 中运行。验证部分永久免费，审批签名与团队网关为付费产品。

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

- 每条决策封存为独立 .epi 文件：SHA-256 完整性 + Ed25519 签名 + 步骤 prev_hash 链
- 离线验证无需账号、许可、服务器或网络（README 承诺 verify 永不要求联网）
- 默认脱敏：API key、token、邮箱、电话、卡号等模式自动抹除
- MCP 服务器提供 5 个工具，收录在 Official MCP Registry

## 适用场景

- 向客户或审计方交付可独立核验的 AI 决策证据文件
- 为 EU AI Act 等监管场景留存的审计追踪材料
- pytest 测试失败时自动生成证据 .epi 文件

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: Record what an AI agent saw, decided, and why — inputs, tool calls, model version (OpenAI, Anthropic, LangChain, MCP
> L44: your own dashboard is what a reviewer trusts least. EPI answers with **one file per decision** that
> L207: `report`), the policy engine, `epi approvers`, `epi review`, `epi org bundle`, every offline check.

## 星数曲线

```mermaid
xychart-beta
    title "mohdibrahimaiml/epi-recorder 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-26"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-29 29 → 2026-12-26 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fc87ae3a2367` · [字段定义](../../DATASET.md)*
