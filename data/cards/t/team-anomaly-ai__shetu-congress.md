# team-anomaly-ai/shetu-congress

⭐ 4 · TypeScript · 推送 2026-12-22 · [GitHub](https://github.com/team-anomaly-ai/shetu-congress) · [官网](https://shetu-congress.vercel.app) · 组织维护

**长假（产假）期间岗位交接与回归保障的 HR 系统**

面向计划性长假（围绕产假设计，适用于两周以上假期）的岗位保全系统：通过孟加拉语/英语/Banglish 的 AI 访谈提取未成文的岗位职责生成 Role Map，AI 提议覆盖方案并由 12 条纯 Python 规则函数校验（覆盖率、容量、签字权限等），回归检查（R8）在职责被永久转移且员工未同意时阻止关单。技术栈 FastAPI + Next.js + PostgreSQL，数据为合成数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段流程：AI 访谈建 Role Map、AI 提议覆盖计划、回归检查守卫职责归还
- 12 条确定性规则引擎（纯 Python 函数+单元测试），模型不做任何决策
- 可插拔 AI 后端：Groq、Gemini、Claude、OpenRouter 或本地模型
- Ask the handover：回答须引用来源，否则拒绝并转交经理

## 适用场景

- 员工休产假前规划职责交接与覆盖安排
- 经理审批覆盖计划并查看每人可用工时负载
- 休假期间由覆盖同事查询交接内容并上报职责变化
- 员工返岗时核对职责变化并申请渐进式复工

## 场景标签

`工作流自动化` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L44: 1. **Before leave**, an AI interview in Bangla, English or Banglish finds the work nobody wrote down and builds a *
> L137: - Pluggable AI: Groq, Gemini, Claude, OpenRouter or a **local model** so company data never leaves the organizatio
> L143: Every rule is a pure Python function in `apps/api/src/shetu_api/domain/rules.py` with unit tests for passing, fail

## 星数曲线

```mermaid
xychart-beta
    title "team-anomaly-ai/shetu-congress 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `afca7f89f6bb` · [字段定义](../../DATASET.md)*
