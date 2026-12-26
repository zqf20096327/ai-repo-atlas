# UpstageAI/korean-tax-calc-mcp

⭐ 106 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**给 AI agent 提供韩国税法计算的 MCP 服务器（139 个工具）**

面向 AI agent 的韩国税务计算 MCP 服务器：以代码而非模型推测执行法人税、所得税、增值税、预扣税、国际税务、继承赠与税计算与税务调整，覆盖 2016–2026 年税率/限额年表，无年表数据的年份直接停止而不估算。每个结果附法规条文出处，支持导出法定格式 Excel 并提供金额校验工具。默认仅暴露 find_tool 检索入口，按工具组按需开启；通过 uvx 从 PyPI 运行，无 key 即可使用，另可选启用 Upstage PDF 表格提取等需要 API key 的工具。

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

- 139 个计算工具，结果附法规条文出处
- 法定格式 Excel 导出（export_workbook）与金额校验（verify_workbook）
- 默认仅显示 find_tool，工具按组按需开启
- 支持韩英双语提问与英文检索词查找工具

## 适用场景

- 让 Claude 等客户端代为计算韩国法人税/增值税申报数额
- 外资企业、外派员工、非居民相关的韩国税务计算
- 将结算资料整理为法定格式 Excel 进行核对

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L15: ## 설치

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-tax-calc-mcp 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-17", "2026-12-26"]
    y-axis "stars" 101 --> 107
    line [102, 103, 105, 106]
```

2026-11-27 102 → 2026-12-26 106（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `920b370878f5` · [字段定义](../../DATASET.md)*
