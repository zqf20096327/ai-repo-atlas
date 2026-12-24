# digitalfactorysn/mcp-dolibarr

⭐ 22 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/digitalfactorysn/mcp-dolibarr) · [官网](https://digitalfactory.sn) · 组织维护

**Dolibarr ERP/CRM 的 MCP 服务器：让 AI 客户端操作 ERP**

面向 Dolibarr ERP/CRM（v18 至 v24+）的 Model Context Protocol 服务器，提供覆盖发票、会计、银行对账、增值税申报、塞内加尔工资计算、合同项目、文档管理等模块的 55+ 工具，供 Claude Desktop、Cursor、Windsurf 等 MCP 客户端调用。内建幂等键、两步确认令牌、乐观锁、生产银行账户保护、HTTP 模式下令牌鉴权与 DNS rebinding 防护等安全机制。通过 npx、npm 全局安装或源码构建使用，需在 Dolibarr 端启用 REST API 并配置 API 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55+ 工具覆盖 Dolibarr 发票、会计、工资、合同、文档等模块
- 两步审批令牌（APPR_*）与幂等键防止误操作
- 支持 SYSCOHADA/PCG 会计准则与塞内加尔 IPRES/CSS/IR 工资计算
- HTTP 模式含令牌鉴权、Host 白名单与速率限制

## 适用场景

- 通过 Claude Desktop 用自然语言查询未付发票并生成账务操作
- 塞内加尔企业按当地法规批量生成工资单与社保申报
- 自动化报价到订单到发票的工作流与定时任务管理

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: > Serveur **Model Context Protocol (MCP)** de niveau entreprise pour Dolibarr ERP/CRM (v18 à v24+).
> L9: > Permet aux modèles et agents IA (Claude, Cursor, Windsurf, Antigravity, etc.) d'agir comme un **Directeur Administ

## 星数曲线

```mermaid
xychart-beta
    title "digitalfactorysn/mcp-dolibarr 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 16 --> 23
    line [17, 18, 19, 20, 21, 22, 22]
```

2026-11-25 17 → 2026-12-24 22（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ebca34c3c871` · [字段定义](../../DATASET.md)*
