# mohdibrahimaiml/epi-recorder

⭐ 29 · HTML · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/mohdibrahimaiml/epi-recorder) · [官网](https://epilabs.org/) · 个人维护

**为 AI agent 决策生成可离线验证的签名记录文件**

Python 库与 CLI：记录 AI agent 每次决策的输入、工具调用、模型版本与人工审批，封装为带 SHA-256 与 Ed25519 签名的 .epi 文件（可选 RFC 3161 时间戳），客户无需账号或联网即可用 epi verify 离线核验完整性。面向向保险、信贷、银行场景出售决策型 agent 的厂商及其审计方。README 明确声明其不构成合规保证或法律意见；团队网关与多数框架适配器属付费 EPI Enterprise，验证路径承诺永久免费。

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

- 每次决策一个 .epi 文件：SHA-256 完整性 + Ed25519 签名 + 步骤链 prev_hash
- 离线验证无需账号、服务器或网络，提供浏览器与独立验证器
- 默认脱敏：API key、token、邮箱、电话、SSN/IBAN 等模式
- 提供 MCP 服务器（5 个工具）与 Claude Desktop .mcpb 安装包

## 适用场景

- 向银行/保险客户交付决策型 agent 时提供可核验的决策证据
- 审计方离线核验供应商提供的决策记录未被篡改
- pytest 失败测试自动生成 .epi 证据文件
- 通过 MCP 客户端在 agent 工作流中封存与比对运行记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: Record what an AI agent saw, decided, and why — inputs, tool calls, model version (OpenAI, Anthropic, LangChain, MCP
> L40: AI vendors selling decision-making agents into **insurance, lending and banking**, and the
> L193: Five tools (`epi_seal_record`, `epi_verify`, `epi_export_summary`, `epi_compare_runs`, `epi_delete_artifact`), lis

## 星数曲线

```mermaid
xychart-beta
    title "mohdibrahimaiml/epi-recorder 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-21"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-29 29 → 2026-12-21 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `175736a8cef3` · [字段定义](../../DATASET.md)*
