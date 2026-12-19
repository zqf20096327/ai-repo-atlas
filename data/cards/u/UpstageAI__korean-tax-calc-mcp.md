# UpstageAI/korean-tax-calc-mcp

⭐ 105 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**韩国税务计算 MCP 服务器：为 AI 代理提供带法条依据的税额计算**

MCP 服务器，将韩国法人税、所得税、增值税、预扣税、国际税务、遗产赠与税等计算与税务调整以代码实现，提供 139 个工具，每个结果附引用法条。税率与限额覆盖 2016–2026 年度表，无对应年份时停止计算而不做推测。支持韩语与英语查询，`find_tool` 接受英文搜索词；多数工具无密钥即可运行，PDF 表格提取与国内可比企业筛选可选调用 Upstage API。结果可导出法定格式 Excel，可经 `verify_workbook` 与人工编制表格对账；README 声明不构成税务咨询。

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

- 139 个税目计算工具，每个结果附引用法条
- 税率·限额年度表覆盖 2016–2026，未知年份停止而非推测
- 导出韩国法定格式 Excel 并提供 `verify_workbook` 金额对账
- 工具说明与 `find_tool` 支持英文查询

## 适用场景

- 让 Claude 之类的 AI 代理代为执行韩国法人税·增值税计算与税务调整
- 外企、外派人员、韩国子公司查询非居民预扣税、外国人单一税率等国际税务问题
- 生成法定格式申报表 Excel 并与手工编制的表格对账

## 场景标签

 · 领域:财税/专业计算工具

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L18: claude mcp add korean-tax-calc -- uvx korean-tax-calc-mcp
> L85: PDF 도구와 국내 비교기업 후보 도구를 뺀 나머지 도구는 생성형 AI 없이 코드로 동작합니다. 그중 시세·공시가격 조회 도구는 KRX·브이월드 공개 데이터를 가져오기만 합니다. PDF 도구와 국내 비교기업

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-tax-calc-mcp 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-17", "2026-12-19"]
    y-axis "stars" 97 --> 106
    line [98, 100, 102, 103, 105, 105]
```

2026-11-20 98 → 2026-12-19 105（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b553f8927bc8` · [字段定义](../../DATASET.md)*
