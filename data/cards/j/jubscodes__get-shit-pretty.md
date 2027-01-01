# jubscodes/get-shit-pretty

⭐ 60 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jubscodes/get-shit-pretty) · [官网](https://gsp.juliaburatto.com/) · 个人维护

**面向 AI 编码工具的设计工程技能系统，从品牌到代码**

GSP 是一套可在终端运行的技能/Agent 包，通过 npm 分发，为 Claude Code 等 AI 编码工具补充设计流程：双钻石架构覆盖品牌（研究、策略、视觉识别、设计系统）与项目（需求、设计、评审、构建、QA）两条流水线，产出 W3C 格式设计令牌、STYLE.md 与组件代码。内置 35 个风格预设、7 个独立设计技能、13 个按设计学科建模的 Agent，支持多模型轮转分配与并行构建。产物集中存放在项目目录的 .design/ 下，状态记录于 STATE.md。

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

- 双钻石流水线：品牌与项目两个完整设计周期，产物写入 .design/ 目录
- 35 个内置风格预设，支持模糊匹配生成设计令牌（W3C 格式）
- 13 个按设计学科建模的专用 Agent，按需加载方法论
- 混合模型分配（Opus/Sonnet）与并行波次构建

## 适用场景

- 给 AI 生成的项目补上品牌研究与设计系统
- 通过 /gsp-style 模糊描述快速获得可用设计令牌
- 从品牌定义一路生成前端组件与页面代码
- 对已构建界面做 Nielsen 启发式与 WCAG 2.2 AA 审计

## 场景标签

`编码 Agent` `代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Design engineering system for AI coding tools.**
> L30: GSP brings design fundamentals into the tools developers already use. Research. Brand. Design systems. UI patterns.
> L161: Two parallel audits: structured design critique (Nielsen's 10 heuristics + brand contract scoring) and WCAG 2.2 AA

## 星数曲线

```mermaid
xychart-beta
    title "jubscodes/get-shit-pretty 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 59 --> 61
    line [60, 60]
```

2026-12-03 60 → 2027-01-01 60（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `6512d0864e0d` · [字段定义](../../DATASET.md)*
