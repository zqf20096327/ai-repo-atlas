# DeHor-Labs/mcp-fiscal-brasil

⭐ 475 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/DeHor-Labs/mcp-fiscal-brasil) · [官网](https://fiscal.dehor.dev) · 组织维护

**面向 AI 助手的巴西税务数据 MCP 服务器（44 个工具）**

连接 AI 助手、ERP、CRM 与巴西财政体系的 MCP 服务器：提供 CNPJ/CPF 查询、Simples Nacional、NF-e 解析与校验、DANFE PDF 生成、XMLDSig 签名验证、SPED/eSocial 离线分析、税制比较与供应商风险评分等 44 个工具，含 6 个高层 agent 工具。多数工具无需 API 密钥，离线表格（NCM/CFOP/CNAE）内置，支持 2026 税改（IBS/CBS）；部分 SEFAZ 工具需本地 A1 证书（mTLS）。除 MCP 外提供 CLI、REST API 与 Node.js wrapper。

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

- 44 个工具覆盖 CNPJ、NF-e、SPED、eSocial、Simples Nacional 与 2026 税改
- 离线解析：NF-e XML 解析、XSD 校验、DANFE PDF 生成、XMLDSig 签名验证
- 多数工具零注册、无 API 密钥，SEFAZ 高级工具可选启用 A1 证书（mTLS 本地处理）
- 多种接口：MCP 服务器、CLI、REST API（含 Web UI demo）与 Node.js wrapper 预览

## 适用场景

- 让 AI 助手用自然语言查询 CNPJ、供应商合规与 Simples Nacional 状态
- 批量筛查供应商并生成 0-100 风险评分
- 在对话中校验 NF-e 密钥、解析发票 XML 并生成 DANFE
- 比较 MEI、Simples、Lucro Presumido 与 Lucro Real 税制场景

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L68: `mcp-fiscal-brasil` conecta assistentes de IA, ERPs, CRMs e automações internas ao universo fiscal brasileiro: **CN
> L3:  O único servidor MCP com suporte nativo a NF-e, NFS-e, SPED, eSocial, Simples Nacional e Reforma Tributária 2026 (I
> L99: - **Múltiplas interfaces**: além do servidor MCP, agora CLI (`mcp-fiscal`), REST API (`mcp-fiscal-api`) com Web UI 

## 星数曲线

```mermaid
xychart-beta
    title "DeHor-Labs/mcp-fiscal-brasil 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 434 --> 475
    line [437, 439, 442, 443, 444, 448, 450, 452, 454, 457, 458, 460, 461, 462, 465, 469, 471, 472, 472]
```

2026-11-25 437 → 2026-12-24 472（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e3ad94aeef68` · [字段定义](../../DATASET.md)*
