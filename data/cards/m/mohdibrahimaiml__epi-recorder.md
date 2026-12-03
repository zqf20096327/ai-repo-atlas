# mohdibrahimaiml/epi-recorder

⭐ 29 · HTML · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/mohdibrahimaiml/epi-recorder) · [官网](https://epilabs.org/) · 组织维护

**把 AI agent 决策封存为可离线验证的审计文件**

为 AI agent 记录输入、工具调用、模型版本与人工审批，并将每次运行封存为带 SHA-256、Ed25519 签名（可选 RFC 3161 时间戳）的 .epi 文件，接收方无需账号或网络即可用 epi verify 离线核验完整性与签名。提供 record 上下文管理器、CLI（verify/view/analyze/keys 等）、本地浏览器查看器与默认脱敏。面向向保险、借贷等行业交付 agent 的厂商及审查方。明确声明不构成合规保证或法律意见；网关与多数框架适配器属付费 Enterprise 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次 agent 运行封存为离线可验证的 .epi 文件（SHA-256 + Ed25519 + 步骤链）
- 默认按模式脱敏 API key、token、邮箱、电话、卡号、SSN
- OpenAI/Anthropic/LangChain 通过 wrap 或回调接入，LangChain 回调免费开源
- MCP 客户端三个工具：epi_seal_record / epi_verify / epi_export_summary

## 适用场景

- 向银行/保险审计方提交可离线核验的 agent 决策证据
- 用 pytest --epi 为失败测试自动留存证据文件
- 接收方在无 Python 环境下用浏览器核验收到的 .epi

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: # Decision records for AI agents
> L7: Record what an AI agent saw, decided, and why — inputs, tool calls, model version (OpenAI, Anthropic, LangChain, MCP
> L197: ## Open core: what is free, what is paid

## 星数曲线

```mermaid
xychart-beta
    title "mohdibrahimaiml/epi-recorder 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-03"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-29 29 → 2026-12-03 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6387a87c1117` · [字段定义](../../DATASET.md)*
