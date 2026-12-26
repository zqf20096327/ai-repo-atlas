# UpstageAI/korean-tax-calc-mcp

⭐ 106 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**面向 AI agent 的韩国税务计算 MCP 服务器（139 个工具）**

以代码而非语言模型猜测执行韩国法人税、所得税、增值税、预扣税与国际税务等计算，每个结果附法条依据；税率与限额覆盖 2016–2026 年，缺年份时停止而非外推。默认只暴露 find_tool 一个入口，其余工具按 13 个分组按需启用。计算结果可导出为韩国法定格式 Excel 并提供核验工具。多数工具无需 API key；PDF 表格提取与可比公司候选工具需 Upstage key。明确声明非税务咨询。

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

- 139 个工具按 13 个分组组织，默认仅显示 find_tool，支持按组或 --tool-profile full 启用
- 计算用代码实现并附法条引用，年份表缺失时停止而非外推
- export_workbook 生成法定格式 Excel，verify_workbook 与手工表格对账
- 支持英文提问与英文搜索词，含非居住者、外派员工、外国子公司等国际税务工具

## 适用场景

- 在 Claude 中用自然语言查询法人税、增值税等税额并核对法条依据
- 从决算资料文件夹生成税务调整与法定格式申报表 Excel
- 为非居住者付款、外派员工、外国子公司股息计算预扣税与抵免
- 用 verify_workbook 校验手工编制 Excel 中的金额

## 场景标签

 · 领域:金融/税务工具

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L11: 세금 계산은 AI가 자주 틀립니다. 이 서버는 법인세·소득세·부가가치세·원천세·국제조세·상속증여세 계산과 세무조정을 코드로 하고, 결과마다 근거 조문을 붙입니다. 세율·한도 연도표는 2016–2026년을 다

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `225117699c62` · [字段定义](../../DATASET.md)*
