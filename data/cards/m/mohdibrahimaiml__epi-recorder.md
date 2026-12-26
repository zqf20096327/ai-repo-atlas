# mohdibrahimaiml/epi-recorder

⭐ 29 · HTML · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/mohdibrahimaiml/epi-recorder) · [官网](https://epilabs.org/) · 个人维护

**为 AI 代理决策生成可离线验证的签名记录文件**

以 Python 库和 CLI 形式提供：记录 AI 代理的输入、工具调用、模型版本与人工审批，将每次决策封装为签名的 .epi 文件（SHA-256、Ed25519、可选 RFC 3161 时间戳），客户或审计方可离线校验，无需账号或服务器。默认按模式脱敏 API key、令牌、邮箱等敏感信息；提供 MCP 服务器供 Claude Desktop 等客户端调用。核心边界：记录与校验免费开源（Apache-2.0），审批、企业网关、云托管为付费产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个决策生成一个密封 .epi 文件，支持离线校验（SHA-256 + Ed25519 + 步骤链）
- 默认按模式脱敏 API key、令牌、邮箱、电话、卡号等敏感信息
- 提供 MCP 服务器（5 个工具），支持 Claude Desktop、Cursor、VS Code 等客户端
- pytest 集成：每个失败测试生成一份 .epi 证据文件

## 适用场景

- 向客户或审计方提供 AI 决策的独立可验证证据
- 金融、医疗等受监管场景留存代理决策审计轨迹
- pytest 测试失败时自动生成可密封的运行证据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: Record what an AI agent saw, decided, and why — inputs, tool calls, model version (OpenAI, Anthropic, LangChain, MCP
> L194: Five tools (`epi_seal_record`, `epi_verify`, `epi_export_summary`, `epi_compare_runs`, `epi_delete_artifact`), lis
> L204: **Recording and checking is free. People signing off is paid.** Free and open source, in this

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `932f591c26a7` · [字段定义](../../DATASET.md)*
