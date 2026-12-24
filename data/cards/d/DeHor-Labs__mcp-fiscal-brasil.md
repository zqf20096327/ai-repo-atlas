# DeHor-Labs/mcp-fiscal-brasil

⭐ 472 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/DeHor-Labs/mcp-fiscal-brasil) · [官网](https://fiscal.dehor.dev) · 组织维护

**面向 AI 助手与 ERP 的巴西财税 MCP 服务器：查 CNPJ、验 NF-e、析 SPED**

以 MCP 服务器形式提供的巴西财税数据接入层，共 44 个工具，默认零注册、零 API key：CNPJ/CPF 查询、NF-e 键值校验、XML 解析、DANFE PDF 生成、XMLDSig 签名验证、SPED/eSocial 离线分析、Simples Nacional/MEI 判定、税制比较与供应商风险评分等，部分工具离线运行。另提供 CLI（mcp-fiscal）、REST API 与 Web UI demo；本地生成 DANFE 与签名校验不需外部密钥，SEFAZ mTLS 相关工具需 opt-in 的 A1 证书，cpfcnpj.com.br 为可选付费数据源。要求 Python 3.11+。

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

- 44 个财税工具，默认零注册、零必填 API key
- NF-e 解析/验证/DANFE 生成/签名校验离线可用
- 6 个高层 agent 工具：合规报告、供应商风险评分、批量 CNPJ 筛查、税制比较
- 多种接口：MCP 服务器、CLI、REST API、Web UI demo 与 Node.js 包装器（preview）

## 适用场景

- 在 Claude Desktop 里用自然语言查询 CNPJ、Simples Nacional 与 NF-e 状态
- ERP/采购流程中批量筛查供应商资质与风险评分
- 离线解析与校验 NF-e XML、生成 DANFE、验证 XMLDSig 签名
- 分析 SPED/EFD/ECD 文件并生成执行摘要与不一致项清单

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L68: `mcp-fiscal-brasil` conecta assistentes de IA, ERPs, CRMs e automações internas ao universo fiscal brasileiro: **CN
> L99: - **Múltiplas interfaces**: além do servidor MCP, agora CLI (`mcp-fiscal`), REST API (`mcp-fiscal-api`) com Web UI 
> L117: **MCP Fiscal Brasil** resolve isso em uma linha: instale o servidor, conecte ao seu assistente de IA, e comece a f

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `dcafc3fcdae3` · [字段定义](../../DATASET.md)*
