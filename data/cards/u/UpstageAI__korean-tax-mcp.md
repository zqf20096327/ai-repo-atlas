# UpstageAI/korean-tax-mcp

⭐ 16 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/UpstageAI/korean-tax-mcp) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护 · 中文 README

**给 AI 代理提供韩国税法依据检索的 MCP 服务器**

以 MCP 服务器形式接入 AI 客户端：按任意基准日查询施行中的韩国税法条文（含施行令/施行规则、附则、附表）、国税厅询问回信/判例/税务审判院审决（附文号与链接）、96 国税收条约及限制税率、居住者三步判定、常设机构（PE）判定与转移定价资料，共 73 个工具（72 个只读，build_tax_memo 保存 Word 文件）。多数工具免密钥运行，仅条文与审决查询需 LAW_OC；默认 stdio，可切换 HTTP 模式。所有工具支持 lang="en" 返回英文结果。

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

- 按 as_of 基准日查询任意日期施行版本的条文、附则与附表
- 检索国税厅解释、判例与税务审判院审决，返回文号与链接
- 96 国税收条约条文与股息/利息/特许权使用费限制税率
- verify_citations/verify_statement 对引文与陈述做原文核对

## 适用场景

- 向 AI 提问韩国税法争议点并获取当时施行的条文与判例依据
- 外国企业/外派人员查询居住者判定、PE 判定与条约限制税率
- 韩国子公司关联交易查询转移定价规定与决定案例
- 起草包含条文、条约与计算依据的税务审查备忘录

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: # korean-tax-mcp — Korea Tax Law MCP (한국 세법)
> L5: 세법 쟁점을 AI에 물으면 **그 시점에 시행 중이던 조문과 국세청 해석·판례·조세심판원 재결례를 문서번호·링크와 함께** 가져오는 MCP 서버입니다(전체 프로필의 업무 도구 73개 — 72개는 읽기 전용, 
> L16: claude mcp add korean-tax -- uvx korean-tax-mcp

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-tax-mcp 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-19", "2026-12-22", "2027-01-01"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-02 13 → 2027-01-01 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d01608596dcc` · [字段定义](../../DATASET.md)*
