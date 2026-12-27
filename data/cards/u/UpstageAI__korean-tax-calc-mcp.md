# UpstageAI/korean-tax-calc-mcp

⭐ 106 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**面向 AI agent 的韩国税务计算 MCP 服务器**

为接入 LLM 客户端（如 Claude）的 MCP 服务器，用代码而非模型生成来完成韩国法人税、所得税、增值税、预扣税及国际税务等计算，139 个工具按 14 个分组管理，默认仅暴露 find_tool 检索工具，每个结果附法律条文引用，2016–2026 年税率表之外的年份直接停止而非估算。支持韩英双语提问，可导出法定格式 Excel 并校验自建工作簿金额。无密钥即可运行，生成式 AI 仅用于 PDF 表格提取等少数工具。README 声明非税务咨询。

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

- 139 个计算工具，结果附条文引用，缺年份表即停止
- find_tool 工具检索，支持英文搜索词与按分组启用
- export_workbook 生成法定格式 Excel，verify_workbook 校验金额
- 无 API key 即可运行，生成式 AI 仅限 PDF 与可比公司工具

## 适用场景

- 让 Claude 等客户端计算法人税调整并导出申报表 Excel
- 外籍员工或驻外人员查询韩国税额与单一税率比较
- 跨国关联交易做正常价格范围与预扣税计算

## 场景标签

 · 领域:财税/专业工具

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L11: 세금 계산은 AI가 자주 틀립니다. 이 서버는 법인세·소득세·부가가치세·원천세·국제조세·상속증여세 계산과 세무조정을 코드로 하고, 결과마다 근거 조문을 붙입니다. 세율·한도 연도표는 2016–2026년을 다
> L18: claude mcp add korean-tax-calc -- uvx korean-tax-calc-mcp

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-tax-calc-mcp 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-17", "2026-12-26", "2026-12-27"]
    y-axis "stars" 101 --> 107
    line [102, 103, 105, 106, 106]
```

2026-11-28 102 → 2026-12-27 106（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ffdea17a9531` · [字段定义](../../DATASET.md)*
