# UpstageAI/korean-tax-calc-mcp

⭐ 108 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**面向 AI agent 的韩国税收计算 MCP 服务器，139 个工具附法条依据**

以 MCP 服务器形式为 AI agent 提供韩国税额计算：法人税、所得税、增值税、预扣税、国际税收、继承赠与税等以代码方式计算，每个结果附带依据条款，税率与限额年度表覆盖 2016–2026 年，无对应年度时停止而非推测。工具按 14 个分组管理，默认仅显示 find_tool，通过它按组开启；结果可导出法定格式 Excel。默认无需 API key 即可运行；PDF 工具与可比公司分类在配置 UPSTAGE_API_KEY 时调用生成式 AI 并在结果中标注。README 明确声明其输出仅为参考，不构成税务代理或咨询。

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

- 139 个税种计算工具，结果附带法规条款依据
- 工具按 14 个分组按需加载，默认仅显示 find_tool
- 无年度税率表时停止而非推测（2016–2026 覆盖）
- 计算结果可导出为法定格式 Excel 供复核

## 适用场景

- 通过 Claude 等客户端对话完成法人税税务调整并导出申报表格式 Excel
- 计算外籍员工单一税率与非居民预扣税
- 核算境外母公司交易的预扣税与转移定价可比公司候选

## 场景标签

 · 领域:财税/专业计算工具

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L11: 세금 계산은 AI가 자주 틀립니다. 이 서버는 법인세·소득세·부가가치세·원천세·국제조세·상속증여세 계산과 세무조정을 코드로 하고, 결과마다 근거 조문을 붙입니다. 세율·한도 연도표는 2016–2026년을 다
> L20: claude mcp add korean-tax-calc -- uvx korean-tax-calc-mcp

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-tax-calc-mcp 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 102 --> 109
    line [103, 105, 106, 107, 108, 108]
```

2026-12-03 103 → 2027-01-02 108（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c840620429ce` · [字段定义](../../DATASET.md)*
