# insideout-ai/make-it-work

⭐ 29 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/insideout-ai/make-it-work) · [官网](https://insideoutai.io/make-it-work) · 组织维护

**面向工程团队的 Claude Code SDLC 工作流技能包**

为 Claude Code 提供 16 个工作流技能，覆盖代码库理解（go-deep 构建结构化知识库与领域/用例技能）、需求细化（close-the-gaps、Gherkin 验收标准）、史诗拆片、按风险分级实现（Lightweight/Planned/TDD 路线）、回归测试、变更评估、代码审查与交付建 PR。知识库通过 CLAUDE.md 强制规则在提交前保持同步。需已安装并认证的 Claude Code；交付发布需单独显式批准。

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

- 16 个技能覆盖从代码库理解到交付的完整 SDLC 流程
- go-deep 构建领域/用例交叉引用知识库，按需加载控制上下文
- 按风险分级选择 Lightweight/Planned/TDD 实现路线
- HTML dashboard 展示进度，支持 Autopilot 顺序执行多个切片

## 适用场景

- 接手大型遗留代码库时快速建立项目知识与测试策略
- 把一个 epic 拆成有序且可独立交付的 story
- 按风险等级走结构化的实现-验证-审查流程
- 多仓库工作区定位 ticket 所属仓库后实施变更

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Workflow skills for Claude Code that connect project knowledge, requirements, implementation, verification, and revi
> L85: Requires Claude Code, installed and authenticated. You can paste requirements directly; fetching ticket IDs require

## 星数曲线

```mermaid
xychart-beta
    title "insideout-ai/make-it-work 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17", "2027-01-02"]
    y-axis "stars" 13 --> 30
    line [14, 15, 27, 28, 29, 29]
```

2026-12-04 14 → 2027-01-02 29（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0ef80efb5941` · [字段定义](../../DATASET.md)*
