# UpstageAI/korean-tax-calc-mcp

⭐ 105 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**面向 AI agent 的韩国税额计算 MCP 服务器（139 个工具，附法条依据）**

用代码而非 LLM 猜测来执行韩国法人税、所得税、增值税、预扣税、国际税务（非居住者预扣、外籍员工单一税率、海外派遣费用、CFC、转移定价、出境税等）的计算与税务调整，每个结果附法律条文依据；税率与限额年表覆盖 2016–2026 年，无对应年份即停止而非估算。结果可导出为韩国法定申报格式 Excel，支持中韩英双语提问，提供 find_tool 自然语言查找工具。README 声明非税务咨询，生成式 AI 仅用于 PDF 工具与可比公司营收行分类（可选）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 139 个税务计算工具，结果附法条引用，无年份表则拒绝估算
- 可导出韩国法定申报格式 Excel 并提供 verify_workbook 金额核对
- 支持英文检索与提问，工具说明首行为英文
- 多数工具无需 API key 即可运行

## 适用场景

- 向 AI 助手提问韩国法人税、增值税、预扣税计算
- 由决算资料生成法定格式税务调整 Excel 供复核
- 外籍员工/外派人员/韩国子公司相关的国际税务计算
- 对自己编制的 Excel 报表金额与计算工具结果做核对

## 场景标签

 · 领域:金融/财税工具

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L11: 세금 계산은 AI가 자주 틀립니다. 이 서버는 법인세·소득세·부가가치세·원천세·국제조세·상속증여세 계산과 세무조정을 코드로 하고, 결과마다 근거 조문을 붙입니다. 세율·한도 연도표는 2016~2026년을 다
> L18: claude mcp add korean-tax-calc -- uvx korean-tax-calc-mcp

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-tax-calc-mcp 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-17", "2026-12-18"]
    y-axis "stars" 97 --> 106
    line [98, 100, 102, 103, 105, 105]
```

2026-11-19 98 → 2026-12-18 105（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `19a8ff71482b` · [字段定义](../../DATASET.md)*
