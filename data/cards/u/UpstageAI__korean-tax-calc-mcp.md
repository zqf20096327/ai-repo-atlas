# UpstageAI/korean-tax-calc-mcp

⭐ 108 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**面向 AI agent 的韩国税收计算 MCP 服务器，139 个工具附法条出处**

以 MCP 服务器形式为 AI agent 提供韩国法人税、所得税、增值税、预扣税与国际税收等计算，税率与限额年表覆盖 2016–2026 年，无对应年份即停止而不估算，每条结果附依据条文。默认仅暴露 find_tool，按工具组按需启用，支持韩英提问与法定格式 Excel 导出；PDF 表格提取等少数工具需配置 UPSTAGE_API_KEY 才调用生成式 AI，其余工具以纯代码运行。README 声明非税务咨询。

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

- 139 个税收计算工具，结果附法条引用
- 税率/限额年表 2016–2026，缺年份即停止不估算
- 默认只显示 find_tool，工具组按连接按需启用
- 可导出韩国法定格式 Excel 并用 verify_workbook 核对金额

## 适用场景

- 让 Claude 等 MCP 客户端用自然语言计算韩国各税种
- 生成法人税税务调整与增值税申报的法定格式 Excel
- 处理外国企业、驻外员工、非居民预扣等国际税务计算
- 用 verify_workbook 核对手工编写的税务 Excel 金额

## 场景标签

 · 领域:金融/财税工具

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L11: 세금 계산은 AI가 자주 틀립니다. 이 서버는 법인세·소득세·부가가치세·원천세·국제조세·상속증여세 계산과 세무조정을 코드로 하고, 결과마다 근거 조문을 붙입니다. 세율·한도 연도표는 2016–2026년을 다
> L126: PDF 도구와 국내 비교기업 후보 도구를 뺀 나머지 도구는 생성형 AI 없이 코드로 동작합니다. 그중 시세·공시가격 조회 도구는 KRX·브이월드 공개 데이터를 가져오기만 합니다. PDF 도구와 국내 비교기

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-tax-calc-mcp 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-17", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 102 --> 109
    line [103, 105, 106, 107, 108, 108]
```

2026-12-02 103 → 2027-01-01 108（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f93b2e57ef47` · [字段定义](../../DATASET.md)*
