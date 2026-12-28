# mohdibrahimaiml/epi-recorder

⭐ 29 · HTML · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/mohdibrahimaiml/epi-recorder) · [官网](https://epilabs.org/) · 个人维护

**为 AI agent 决策生成可离线验证的签名记录文件**

面向 AI agent 的决策记录库：在运行时捕获模型输入、工具调用、模型版本（OpenAI、Anthropic、LangChain、MCP）与人工审批，将每次决策封装为带 SHA-256 哈希与 Ed25519 签名的 `.epi` 文件，可选 RFC 3161 时间戳。客户或审计方无需账号、服务器或网络即可用 `epi verify` 离线核验完整性与签名，`epi view` 本地浏览，`epi analyze` 输出故障与策略摘要。默认按模式脱敏 API key、邮箱、卡号等敏感字段。以 PyPI 包提供，附带 MCP server 与 pytest 集成；审批签名、团队网关等为企业付费功能。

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

- 每个决策生成单个密封 `.epi` 文件（SHA-256 + Ed25519 签名 + 步骤链）
- `epi verify` 离线核验，无需账号、许可证或网络
- 默认按模式脱敏 API key、token、邮箱、卡号等模式
- 提供 MCP server 与 pytest（`--epi`）集成

## 适用场景

- 向客户或审计方提供可独立核验的 AI 决策证据
- 在金融、保险等监管场景留存 agent 决策轨迹
- 用 pytest 为失败测试生成密封证据文件
- 通过 MCP 客户端（Claude Desktop、Cursor、VS Code）封存与核验记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: Record what an AI agent saw, decided, and why — inputs, tool calls, model version (OpenAI, Anthropic, LangChain, MCP
> L44: your own dashboard is what a reviewer trusts least. EPI answers with **one file per decision** that
> L151: |Extra|Adds|

## 星数曲线

```mermaid
xychart-beta
    title "mohdibrahimaiml/epi-recorder 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-29 29 → 2026-12-28 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7983737fdae2` · [字段定义](../../DATASET.md)*
