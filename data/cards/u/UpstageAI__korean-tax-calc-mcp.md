# UpstageAI/korean-tax-calc-mcp

⭐ 103 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/UpstageAI/korean-tax-calc-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护 · 中文 README

**面向 AI agent 的韩国税收计算 MCP 服务器（139 个工具）**

以代码而非猜测方式执行韩国法人税、所得税、增值税、预扣税、国际税收、继承赠与税的计算与税务调整，每个结果附带法条依据；税率与限额年度表覆盖 2016–2026，无对应年份即停止而非估算。以 MCP 服务器形式接入 Claude 等 agent（`claude mcp add` + uvx），无需 API key 即可运行；支持中英提问、`find_tool` 工具检索、法定格式 Excel 导出与核验。另有姊妹服务器负责法条/解释/判例检索，生成式 AI 仅用于 PDF 工具与可比公司分类（可选）。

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
- 税率·限额年度表覆盖 2016–2026，无年份即停止
- 法定格式 Excel 导出（export_workbook）与金额核验（verify_workbook）
- 无 key 可运行；可选 UPSTAGE/LAW_OC/VWORLD/DART key 扩展功能

## 适用场景

- 通过 Claude 用自然语言查询韩国各税种应纳税额与加算税
- 从决算资料文件夹生成法人税税务调整与增值税申报法定格式 Excel
- 外国企业、驻外人员、韩国子公司的国际税收计算（转移定价、非居民预扣等）
- 对自建 Excel 报告中的金额与计算工具结果进行核验

## 场景标签

 · 领域:财税/专业计算工具

## 证据(README 行号)

> L9: **Korean tax calculations for AI agents — code, not guesses.**
> L11: 세금 계산은 AI가 자주 틀립니다. 이 서버는 법인세·소득세·부가가치세·원천세·국제조세·상속증여세 계산과 세무조정을 코드로 하고, 결과마다 근거 조문을 붙입니다. 세율·한도 연도표는 2016~2026년을 다
> L18: claude mcp add korean-tax-calc -- uvx korean-tax-calc-mcp

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-tax-calc-mcp 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-05"]
    y-axis "stars" 0 --> 113
    line [95, 3, 97, 98, 100, 102, 103, 103]
```

2026-11-02 95 → 2026-12-05 103（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7692fdc030ac` · [字段定义](../../DATASET.md)*
