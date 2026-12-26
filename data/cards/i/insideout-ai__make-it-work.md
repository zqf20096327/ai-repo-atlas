# insideout-ai/make-it-work

⭐ 29 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/insideout-ai/make-it-work) · [官网](https://insideoutai.io/make-it-work) · 组织维护

**面向 Claude Code 的开源 SDLC 工作流技能集**

为 Claude Code 提供的 16 个工作流技能，覆盖代码库理解、需求梳理、实现、验证与发布环节：onboarding 生成项目知识库与测试策略，drive-the-epic 将想法拆为带依赖关系的 story，implement 按风险分级走 Lightweight/Planned/TDD 路线并输出审查后的变更与 HTML dashboard。面向处理大型、含领域规则的历史代码库的工程团队。要求已安装并认证 Claude Code；交付（commit/push/PR）需用户单独批准。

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

- 16 个以 /make-it-work:<skill> 调用的工作流技能
- go-deep 构建带交叉引用地图的结构化代码库知识库，按需加载以控制上下文
- implement 按风险分级选择路线，交付需显式批准，变更保持未提交
- CLAUDE.md 强制规则保持知识库与代码同步

## 适用场景

- 新成员接手大型既有代码库时快速建立项目知识库与测试策略
- 将产品想法经评审与切片拆解为可独立交付的 story
- 从 ticket 出发走计划、测试、实现、审查到 PR 的完整流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Workflow skills for Claude Code that connect project knowledge, requirements, implementation, verification, and revi
> L60: 16 skills, from codebase onboarding to delivery. Invoke any skill as `/make-it-work:<skill-name>`; the links below 

## 星数曲线

```mermaid
xychart-beta
    title "insideout-ai/make-it-work 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-26"]
    y-axis "stars" 13 --> 30
    line [14, 15, 27, 28, 29, 29]
```

2026-11-27 14 → 2026-12-26 29（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d6f04c88d8aa` · [字段定义](../../DATASET.md)*
