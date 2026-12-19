# leonardobetti/pd-portfolio-review

⭐ 40 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/leonardobetti/pd-portfolio-review) · [官网](https://pd-portfolio-review.vercel.app/) · 个人维护

**AI agent 技能：像招聘评审一样给产品设计师作品集打分报告**

一个可安装的 agent 技能（SKILL.md 格式，遵循 Agent Skills 开放标准）：用户给出作品集 URL 后，技能按招聘评审的路径浏览首页、项目列表、案例页，输出满分 100 的评分报告，含优势、问题、红旗检查、最多五条按优先级排列的修复项及验收标准。评分权重与判定区间（80+ 可投递等）为该技能自定义，检查项依据 UXfolio 2026 研究；每条发现标注 Rendered/Source/Unverified 证据等级。通过 npx skills CLI 安装，支持 Claude Code、Cursor、Codex 等多个 agent 工具；仓库为 monorepo，含 Next.js 营销落地页。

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

- 满分 100 的六区域评分体系与四档判定区间
- 每条发现标注 Rendered/Source/Unverified 证据等级
- 内置公平性规则（不从视觉精致度推断资历等）
- 27 条评测用例与本地 fixtures 验证技能行为

## 适用场景

- 投递前自查作品集得分与优先修复项
- 目标岗位定向获取评审视角的问题清单
- 作为 agent 技能集成到 Claude Code/Cursor 等工具中复用评审流程

## 场景标签

 · 领域:设计/职业工具

## 证据(README 行号)

> L3: An AI skill that reviews product designer portfolios (and UX / UI portfolios) the way a busy hiring reviewer would. 
> L20: 3. You get a scored report: strengths, problems, a red-flag check, open checks, questions only you can answer, and 
> L86: Follows the open Agent Skills standard. Agents look for a folder named `pd-portfolio-review` with `SKILL.md` inside

## 星数曲线

```mermaid
xychart-beta
    title "leonardobetti/pd-portfolio-review 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 35 --> 42
    line [36, 37, 38, 39, 40, 41, 40, 41, 40, 40]
```

2026-11-20 36 → 2026-12-19 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0244c8eb230b` · [字段定义](../../DATASET.md)*
