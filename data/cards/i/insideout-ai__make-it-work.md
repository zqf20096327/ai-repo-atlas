# insideout-ai/make-it-work

⭐ 29 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/insideout-ai/make-it-work) · [官网](https://insideoutai.io/make-it-work) · 组织维护

**为 Claude Code 提供 SDLC 工作流技能的插件包**

面向 Claude Code 的工作流技能集合，包含 16 个以斜杠命令调用的技能，覆盖三个流程：Onboarding（go-deep 构建代码库知识库与测试策略）、Drive the Epic（从想法经塑形、评审、切分生成有序 story 文件）、Implement（按风险走 Lightweight/Planned 路线，支持 TDD，产出经评审的本地变更与最终包）。通过 marketplace 安装为 Claude Code 插件，依赖已安装并认证的 Claude Code；交付（commit/push/PR）需用户单独显式批准。MIT 许可，面向处理大型复杂代码库的工程团队。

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

- 16 个斜杠命令技能，覆盖从代码库理解到交付的 SDLC 环节
- go-deep 将代码库映射为领域/用例技能知识库，按需加载控制上下文体积
- implement 按风险分级选择 Lightweight 或 Planned 路线，TDD 为显式选项
- CLAUDE.md 中写入强制规则，提交前检查知识与文档是否需同步

## 适用场景

- 为大型既有代码库建立可复用的项目知识与测试策略地图
- 把一段想法或 brief 经评审切分成有序可执行的用户故事
- 以 story 文件为单位走完实现、验证、评审到打包的流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Workflow skills for Claude Code that connect project knowledge, requirements, implementation, verification, and revi
> L60: 16 skills, from codebase onboarding to delivery. Invoke any skill as `/make-it-work:<skill-name>`; the links below 
> L85: Requires Claude Code, installed and authenticated. You can paste requirements directly; fetching ticket IDs require

## 星数曲线

```mermaid
xychart-beta
    title "insideout-ai/make-it-work 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-20"]
    y-axis "stars" 11 --> 30
    line [12, 13, 14, 15, 27, 28, 29, 29]
```

2026-11-21 12 → 2026-12-20 29（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ac31ad8ccb1f` · [字段定义](../../DATASET.md)*
