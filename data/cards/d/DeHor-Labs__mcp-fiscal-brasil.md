# DeHor-Labs/mcp-fiscal-brasil

⭐ 481 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/DeHor-Labs/mcp-fiscal-brasil) · [官网](https://fiscal.dehor.dev) · 组织维护

**连接 AI 助手与巴西财税数据的 MCP 服务器**

面向巴西财税场景的 MCP 服务器，提供 44 个工具覆盖 CNPJ/CPF 查询、NF-e/NFC-e 解析校验、DANFE PDF 生成、SPED/eSocial 离线分析、Simples Nacional 查询及 2026 税改（IBS/CBS）内容；内嵌 NCM/CFOP/CNAE 离线参考表，多数工具无需注册或 API key。除 MCP 外提供 CLI、REST API 与 Web UI demo，供应商尽调、批量筛查、税制比较等 6 个高层 agent 工具；SEFAZ mTLS 相关操作需用户自备 A1 证书（可选）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 44 个财税工具，含 6 个高层 agent 工具（供应商风险评分、批量筛查、税制比较等）
- NF-e XML 离线解析、XSD 校验、XMLDSig 签名校验与 DANFE PDF 生成
- 内嵌 NCM/CFOP/CNAE 离线参考表，基础工具无需 API key
- 多接口形态：MCP 服务器、CLI（mcp-fiscal）、REST API 与 Web UI demo

## 适用场景

- 在 Claude Desktop 中用自然语言查询 CNPJ、Simples Nacional 与 NF-e 状态
- 采购前对供应商做合规筛查与风险评分
- 将 NF-e/SPED 文件交给 AI 助手做解析与摘要
- 为 ERP 或内部自动化接入巴西财税查询能力

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L68: `mcp-fiscal-brasil` conecta assistentes de IA, ERPs, CRMs e automações internas ao universo fiscal brasileiro: **CN
> L70: Ele não tenta ser um catálogo genérico de dados públicos. A proposta é ser uma vertical de produto: transformar con
> L99: - **Múltiplas interfaces**: além do servidor MCP, agora CLI (`mcp-fiscal`), REST API (`mcp-fiscal-api`) com Web UI 

## 星数曲线

```mermaid
xychart-beta
    title "DeHor-Labs/mcp-fiscal-brasil 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 445 --> 484
    line [448, 450, 452, 454, 457, 458, 460, 461, 462, 465, 469, 471, 472, 475, 480, 481]
```

2026-12-02 448 → 2026-12-31 481（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `6b5e73ca6ea4` · [字段定义](../../DATASET.md)*
