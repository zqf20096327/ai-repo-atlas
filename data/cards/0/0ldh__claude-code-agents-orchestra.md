# 0ldh/claude-code-agents-orchestra

⭐ 86 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/0ldh/claude-code-agents-orchestra) · 个人维护

**给 Claude Code 用户的 40+ 专项 AI 子代理插件集合与编排工作流**

以 Claude Code 插件形式分发的提示词集合：40+ 个各司其职的专项子代理（架构、开发、语言、测试、DevOps、数据/ML、金融/Web3 等），每个代理独立上下文窗口执行任务并回报。提供三种使用方式：用户按名调用、Claude 自动委派、以及先出计划待用户批准的编排工作流，支持 direct:/force plan:/skip approval: 前缀控制流程。代理按 Opus/Sonnet 分配模型，可通过环境变量统一覆盖或按 deny 列表禁用；也可手动复制单个代理文件到 ~/.claude/agents/ 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 个专项子代理，按编排/架构/开发/测试/DevOps/数据等类别组织
- 编排工作流：tech-lead-orchestrator 规划分步骤并分派代理，计划需用户批准
- 支持 @提及调用、按名调用或由 Claude 自动委派
- 可通过 settings.json 统一子代理模型、按 deny 列表禁用不需要的代理

## 适用场景

- 在 Claude Code 里让专门代理做代码评审、安全审计、调试等单一任务
- 把大型开发任务交给编排工作流：先出执行计划再并行执行
- 按项目定制：禁用不需要的代理或统一子代理模型控制成本
- 手动复制个别代理文件到团队仓库共享使用

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: > More than 40 specialist subagents for Claude Code, and an optional workflow that puts them to work together. See t
> L16: /plugin install orchestra --marketplace 0ldh/claude-code-agents-orchestra

## 星数曲线

```mermaid
xychart-beta
    title "0ldh/claude-code-agents-orchestra 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-18", "2026-12-31"]
    y-axis "stars" 85 --> 88
    line [86, 87, 86, 86]
```

2026-12-02 86 → 2026-12-31 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8070920c7bd5` · [字段定义](../../DATASET.md)*
