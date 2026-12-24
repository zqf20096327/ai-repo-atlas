# UpstageAI/korean-tax-calc-mcp

⭐ 105 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**面向 AI agent 的韩国税额计算 MCP 服务器（139 个工具，含法条出处）**

以 MCP 服务器形式向 AI agent 提供韩国税额计算与税务调整：覆盖法人税、所得税、增值税、预扣税、国际税务（非居民预扣、外籍劳工单一税率、外国子公司股息、转移定价、国外转出税等）。计算由代码完成而非生成式 AI，结果附法条依据；税率与限额年表覆盖 2016–2026，缺年表时停止而不估算。默认仅暴露 find_tool，其余工具按分组开启；可导出法定格式 Excel 并提供核对工具。声明非税务咨询。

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

- 139 个税额计算工具，每个结果附法条出处
- 计算用代码实现，生成式 AI 仅用于 PDF 表格提取与可比公司营收行分类（可选）
- find_tool 支持韩语/英语检索，工具按分组（local_tax、international 等）按需启用
- export_workbook 生成韩国法定申报格式 Excel，verify_workbook 核对金额

## 适用场景

- 让 Claude 类客户端计算韩国法人税、增值税并生成申报格式 Excel
- 处理外国企业、外派人员、韩国子公司的国际税务计算
- 从决算资料（账簿、合同）出发做税务调整与预扣申报书编制

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L126: PDF 도구와 국내 비교기업 후보 도구를 뺀 나머지 도구는 생성형 AI 없이 코드로 동작합니다. 그중 시세·공시가격 조회 도구는 KRX·브이월드 공개 데이터를 가져오기만 합니다. PDF 도구와 국내 비교기

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-tax-calc-mcp 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-17", "2026-12-24"]
    y-axis "stars" 99 --> 106
    line [100, 102, 103, 105, 105]
```

2026-11-25 100 → 2026-12-24 105（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `62fcaae97baa` · [字段定义](../../DATASET.md)*
