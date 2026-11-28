# UpstageAI/korean-tax-calc-mcp

⭐ 102 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**给 AI agent 用的韩国税务计算 MCP 服务器（139 个工具）**

面向 AI agent 的韩国税务计算 MCP 服务器：以代码而非模型猜测执行法人税、所得税、增值税、预扣税、国际税务等计算，每个结果附带法条依据；税率与限额按 2016–2026 年度表查取，无对应年度时停止而非估算。139/144 个工具不依赖生成式 AI 即可运行，3 个 PDF 工具与可比企业筛选工具可选调用 Upstage API。支持英文提问与工具检索，可导出法定格式 Excel，声明非税务咨询。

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

- 139 个计算工具以代码执行并附法条引用
- 税率·限额年度表覆盖 2016–2026，缺表年份停止计算
- 支持英文提问，find_tool 接受英文检索词
- 可导出法定格式 Excel 并提供 verify_workbook 检算

## 适用场景

- 通过 Claude 等 MCP 客户端查询韩国法人税·增值税·预扣税
- 为驻外员工、外派人员计算单一税率与费用分摊
- 生成法人税税务调整与法定格式 Excel 审阅文件
- 处理非居民预扣、外国子公司分红等国际税务计算

## 场景标签

 · 领域:财税/专业计算工具

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L11: 세금 계산은 AI가 자주 틀립니다. 이 서버는 법인세·소득세·부가가치세·원천세·국제조세·상속증여세 계산과 세무조정을 코드로 하고, 결과마다 근거 조문을 붙입니다. 도구 144개, 세율·한도 연도표 2016~
> L18: claude mcp add korean-tax-calc -- uvx korean-tax-calc-mcp

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-tax-calc-mcp 星数(近 12 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-26", "2026-11-28"]
    y-axis "stars" 0 --> 111
    line [3, 48, 85, 87, 93, 95, 3, 97, 98, 100, 102, 102]
```

2026-10-26 3 → 2026-11-28 102（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `dec4fdd249b2` · [字段定义](../../DATASET.md)*
