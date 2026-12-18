# UpstageAI/korean-tax-calc-mcp

⭐ 105 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**给 AI agent 提供韩国税收代码化计算与法定书表导出的 MCP 服务器**

面向 AI agent 的韩国税务 MCP 服务器：以代码而非模型推测方式执行法人税、所得税、增值税、预扣税、国际税务、继承赠与税等 139 个计算工具，覆盖 2016–2026 年税率/限额年表，无对应年份即停止而非估算，结果附条款出处。通过 uvx 运行、无需 API key，配 find_tool 支持英韩检索；可导出法定书式 Excel 并提供 verify_workbook 核对。声明非税务咨询，生成式 AI 仅用于 PDF 工具与可比公司营收行分类（可选）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 139 个以代码执行的税目计算工具，结果附法条引用
- 2016–2026 年税率/限额年表，缺年份则停止不估
- 法定书式 Excel 导出（export_workbook）与金额核对（verify_workbook）
- find_tool 支持英韩自然语言检索工具，无 key 亦可运行

## 适用场景

- 让 Claude 类 agent 完成法人税/增值税的税务调整计算
- 处理外国企业、驻在员、韩国子公司的国际税务计算
- 生成法定书式 Excel 申报表并与手工作表核对金额

## 场景标签

 · 领域:财税/专业工具

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L18: claude mcp add korean-tax-calc -- uvx korean-tax-calc-mcp
> L66: 선택 키: `LAW_OC`(세무조사 판정 도구의 법제처 조문 조회), `UPSTAGE_API_KEY`(PDF 표 추출·공시 매출 행 분류), `VWORLD_KEY`(부동산 공시가격 조회), `DART_API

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1b72757f857b` · [字段定义](../../DATASET.md)*
