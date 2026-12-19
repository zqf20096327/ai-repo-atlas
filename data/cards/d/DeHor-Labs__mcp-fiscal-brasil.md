# DeHor-Labs/mcp-fiscal-brasil

⭐ 471 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/DeHor-Labs/mcp-fiscal-brasil) · [官网](https://fiscal.dehor.dev) · 组织维护

**面向 AI 助手的巴西税务数据 MCP 服务器**

通过 MCP 协议将巴西财税数据（CNPJ/CPF、NF-e、NFS-e、SPED、eSocial、Simples Nacional、2026 税改 IBS/CBS）接入 AI 助手、ERP 与自动化流程，共 44 个工具。默认零注册、无需 API key，多数查询走 BrasilAPI 等免费来源；XML 解析、校验位验证、DANFE 生成、XSD/签名校验离线完成；6 个高层 agent 工具输出供应商风险评分、合规报告与税制对比。可选 opt-in 接入 cpfcnpj.com.br 付费数据源与 A1 数字证书（mTLS）。除 MCP 服务器外还提供 CLI、REST API 与 Web UI。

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

- 44 个工具覆盖 CNPJ、NF-e、SPED、eSocial、Simples Nacional 等巴西财税域
- 6 个高层 agent 工具：供应商风险评分、批量筛查、合规报告、税制对比
- 零注册零 key 的默认路径，XML 解析/DANFE 生成/签名校验离线完成
- 多接口形态：MCP 服务器、CLI、REST API + Web UI、Node.js wrapper

## 适用场景

- 在 Claude Desktop 里用自然语言查询公司 CNPJ 与 Simples Nacional 状态
- 校验 NF-e 44 位密钥、解析 XML 并生成 DANFE PDF
- 对供应商名录批量做合规筛查与风险评分
- 对比 MEI/Simples/Lucro Presumido/Lucro Real 做税务规划

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L28: uvx mcp-fiscal-brasil
> L66: `mcp-fiscal-brasil` conecta assistentes de IA, ERPs, CRMs e automações internas ao universo fiscal brasileiro: **CN
> L97: - **Múltiplas interfaces**: além do servidor MCP, agora CLI (`mcp-fiscal`), REST API (`mcp-fiscal-api`) com Web UI 

## 星数曲线

```mermaid
xychart-beta
    title "DeHor-Labs/mcp-fiscal-brasil 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 431 --> 472
    line [434, 435, 436, 437, 439, 442, 443, 444, 448, 450, 452, 454, 457, 458, 460, 461, 462, 465, 469, 469]
```

2026-11-20 434 → 2026-12-19 469（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `2777e209cb98` · [字段定义](../../DATASET.md)*
