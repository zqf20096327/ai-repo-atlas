# UpstageAI/korean-tax-calc-mcp

⭐ 105 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**面向 AI agent 的韩国税务计算 MCP 服务器（139 个工具）**

以 MCP 服务器形式向 AI agent 提供韩国税额计算与税务调整能力，覆盖法人税、所得税、增值税、预扣税、国际税务（非居住者预扣、外国劳动者单一税率、外国子公司股息、转移定价、出境税等）共 139 个工具，每个结果附法律条文出处。税率与限额表覆盖 2016–2026 年，无表年份直接停止而非推算。除 PDF 工具与可比公司筛选外全部为确定性代码执行，无需 API key；支持韩英双语查询，可导出法定格式 Excel 工作簿并提供金额校验工具。README 明确声明非税务咨询。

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

- 139 个税务计算工具，结果附法律条文出处
- 税额以代码计算，无表年份停止而非推算
- 默认无需 API key 即可运行，工具说明首行为英文并支持英文检索
- 导出法定格式 Excel，配套 verify_workbook 金额核对工具

## 适用场景

- 让 Claude 等 AI 客户端直接计算韩国法人税、增值税、预扣税
- 外籍员工或外派人员比较单一税率 19% 与累进税率
- 根据结算资料文件夹生成税务调整与法定格式申报 Excel
- 转移定价正常价格范围与可比公司筛选

## 场景标签

 · 领域:财税/专业工具

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L18: claude mcp add korean-tax-calc -- uvx korean-tax-calc-mcp

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-tax-calc-mcp 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-02", "2026-12-17", "2026-12-23"]
    y-axis "stars" 99 --> 106
    line [100, 102, 103, 105, 105]
```

2026-11-24 100 → 2026-12-23 105（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ce588ae0e92a` · [字段定义](../../DATASET.md)*
