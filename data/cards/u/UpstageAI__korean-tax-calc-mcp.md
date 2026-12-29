# UpstageAI/korean-tax-calc-mcp

⭐ 107 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**面向 AI agent 的韩国税收计算 MCP 服务器（139 个工具）**

以代码而非猜测方式计算韩国法人税、所得税、增值税、预扣税、国际税务等，每个结果附法规条文依据；税率与限额年表覆盖 2016–2026，无对应年份即停止而非估算。默认仅在工具列表暴露 find_tool，按需启用工具组；无需 API key 即可运行，PDF 表格提取与可比公司候选工具在配置 UPSTAGE_API_KEY 时调用 Upstage。可导出法定格式 Excel，并通过 uvx 安装、支持 HTTP 远程运行。声明非税务咨询。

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

- 139 个计算工具，结果附法规条文引用
- find_tool 渐进式工具发现，支持英文检索
- export_workbook 生成韩国法定格式 Excel，verify_workbook 交叉核对金额
- 无 API key 即可运行；部分 AI 工具需 UPSTAGE_API_KEY

## 适用场景

- 让 Claude 等 MCP 客户端计算 2025 事业年度法人税调整并导出申报表 Excel
- 外派员工、外国子公司股息、常设机构等国际税务场景计算
- 用 verify_workbook 核对手工编制报表中的金额

## 场景标签

 · 领域:金融/财税工具

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L18: claude mcp add korean-tax-calc -- uvx korean-tax-calc-mcp

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-tax-calc-mcp 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-17", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 101 --> 108
    line [102, 103, 105, 106, 107, 107]
```

2026-11-30 102 → 2026-12-29 107（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `5c6a7f6311a0` · [字段定义](../../DATASET.md)*
