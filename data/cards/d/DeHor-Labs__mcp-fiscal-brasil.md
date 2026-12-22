# DeHor-Labs/mcp-fiscal-brasil

⭐ 471 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/DeHor-Labs/mcp-fiscal-brasil) · [官网](https://fiscal.dehor.dev) · 组织维护

**面向 AI 助手与 ERP 的巴西财税 MCP 服务器，提供 44 个工具**

MCP 服务器，将巴西财税数据（CNPJ、CPF、NF-e、NFS-e、SPED、eSocial、Simples Nacional、2026 税改 IBS/CBS）封装为 44 个工具供 AI 助理、ERP、CRM 调用。默认无注册、无 API key，含离线 XML 解析、XSD 校验、DANFE PDF 生成与离线参考表（NCM/CFOP/CNAE）；SEFAZ 相关工具可选启用 A1 证书做本地 mTLS 与 XMLDSig。同一核心另提供 CLI、REST API、Web UI 与 Node.js wrapper。通过 uvx 从 PyPI 运行，配置 Claude Desktop 即可使用。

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

- 44 个工具，含 6 个高层 agentic 工具（供应商风险评分、批量 CNPJ 筛查、税制对比等）
- NF-e XML 解析、XSD 校验、XMLDSig 签名验证与 DANFE PDF 生成为离线能力
- 内嵌离线参考表（NCM、CFOP、CNAE），支持 2026 税改（IBS/CBS）字段
- A1 证书 mTLS 在本地完成，证书与密码不外发

## 适用场景

- 在 Claude Desktop 中用自然语言查询 CNPJ、Simples Nacional 与 NF-e 状态
- 供应商尽调：批量给供应商打风险分并给出合规建议
- 解析与校验 NF-e XML、验证签名、生成 DANFE PDF
- 对比 MEI、Simples、Lucro Presumido、Lucro Real 做税务规划

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L68: `mcp-fiscal-brasil` conecta assistentes de IA, ERPs, CRMs e automações internas ao universo fiscal brasileiro: **CN
> L70: Ele não tenta ser um catálogo genérico de dados públicos. A proposta é ser uma vertical de produto: transformar con
> L99: - **Múltiplas interfaces**: além do servidor MCP, agora CLI (`mcp-fiscal`), REST API (`mcp-fiscal-api`) com Web UI 

## 星数曲线

```mermaid
xychart-beta
    title "DeHor-Labs/mcp-fiscal-brasil 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 433 --> 474
    line [436, 437, 439, 442, 443, 444, 448, 450, 452, 454, 457, 458, 460, 461, 462, 465, 469, 471, 471]
```

2026-11-23 436 → 2026-12-22 471（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `008ccdc3f15d` · [字段定义](../../DATASET.md)*
