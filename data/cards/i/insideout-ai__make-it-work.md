# insideout-ai/make-it-work

⭐ 29 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/insideout-ai/make-it-work) · [官网](https://insideoutai.io/make-it-work) · 组织维护

**面向工程团队的 Claude Code SDLC 工作流技能集**

为 Claude Code 提供的 16 个软件开发生命周期工作流技能，覆盖三条路径：onboarding 将现有代码库映射为知识库并建立测试策略；drive-the-epic 把想法细化为切片故事；implement 按风险选择轻量或计划路径完成实现、验证与代码评审。机制上以 go-deep 生成的领域/用例技能与交叉引用地图按需加载上下文，并通过 CLAUDE.md 强制知识库与代码同步。交付（提交、推送、PR）需用户单独显式批准；票据拉取需另行配置 tracker 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个可按 /make-it-work:<skill> 调用的 SDLC 技能
- go-deep 构建结构化知识库与领域/用例交叉引用地图
- 按风险分级选择 Lightweight 或 Planned 实现（含 TDD 显式选项）
- Autopilot 支持多仓库切片顺序执行与检查点保存，交付需显式批准

## 适用场景

- 为新加入的大型代码库建立项目知识与测试策略
- 把一份需求简报拆解为有依赖关系的可执行故事
- 让 Claude Code 在项目上下文约束下完成票据实现与评审

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Workflow skills for Claude Code that connect project knowledge, requirements, implementation, verification, and revi
> L60: 16 skills, from codebase onboarding to delivery. Invoke any skill as `/make-it-work:<skill-name>`; the links below 

## 星数曲线

```mermaid
xychart-beta
    title "insideout-ai/make-it-work 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22"]
    y-axis "stars" 12 --> 30
    line [13, 14, 15, 27, 28, 29, 29]
```

2026-11-23 13 → 2026-12-22 29（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1a7ccdcdd77e` · [字段定义](../../DATASET.md)*
