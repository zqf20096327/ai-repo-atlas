# jubscodes/get-shit-pretty

⭐ 60 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jubscodes/get-shit-pretty) · [官网](https://gsp.juliaburatto.com/) · 个人维护

**给 AI 编码工具注入设计流程的品牌与设计工程技能系统**

以 CLI 安装到终端的设计工程系统，为 AI 编码工具提供从品牌战略到代码落地的双菱形流程：品牌菱形（brief、市场研究、战略、视觉识别、设计系统）与项目菱形（范围、研究、屏幕设计、评审、构建、QA），产物落在项目 .design/ 目录并以 STATE.md 跟踪状态。内置 35 个风格预设（模糊匹配生成 W3C 格式 design tokens）、7 个可独立运行的专业技能（色彩/字体/图标/无障碍等）和 13 个按设计学科建模的 agent，构建阶段以并行 wave 与轮换模型分配执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双菱形流程：品牌与项目两个完整设计周期，产物落在 .design/ 并支持会话恢复
- 35 个风格预设，模糊匹配生成 W3C design tokens 与 STYLE.md
- 13 个按真实设计学科建模的 agent，按需加载方法论并各自拥有独立上下文窗口
- 构建阶段并行 wave + 轮换模型分配（Opus/Sonnet），评审阶段混合模型分工

## 适用场景

- 用 AI 编码工具开发应用时获得品牌化、有设计系统的 UI 而非模板化外观
- 设计师在代码优先环境中把设计决策固化为 tokens 与组件规范
- 对已有品牌做审计与演进，或把品牌主题安装进 shadcn 代码库
- 对生成代码做 WCAG 2.2 AA 无障碍检查与设计走查

## 场景标签

 · 领域:开发工具/设计工程

## 证据(README 行号)

> L3: **Design engineering system for AI coding tools.**
> L32: GSP brings design fundamentals into the tools developers already use. Research. Brand. Design systems. UI patterns.
> L163: Two parallel audits: structured design critique (Nielsen's 10 heuristics + brand contract scoring) and WCAG 2.2 AA

## 星数曲线

```mermaid
xychart-beta
    title "jubscodes/get-shit-pretty 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-24"]
    y-axis "stars" 56 --> 61
    line [58, 57, 58, 59, 60, 60]
```

2026-11-25 58 → 2026-12-24 60（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `95265cb79fb7` · [字段定义](../../DATASET.md)*
