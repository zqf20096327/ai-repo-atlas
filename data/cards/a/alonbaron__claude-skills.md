# alonbaron/claude-skills

⭐ 13 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/alonbaron/claude-skills) · [官网](https://github.com/alonbaron/claude-skills/releases/latest) · 个人维护

**面向 Claude Code 开发者的七个技能插件与无人值守构建循环**

以 Claude Code 插件市场包形式分发，包含 architect、review-swarm、ask-the-council、prompt-generator、up-to-date、ponytail、improve 七个技能和一个无人值守 build-loop 工作流。技能通过斜杠命令或自然语言触发，按任务形态主动启动，并各自声明不适用边界。作者用 31 个行为评测用例对比有无插件的表现，并在 README 中给出逐技能的触发率与评分方法。可在 Claude Code CLI 与 VS Code 扩展中运行，已在 macOS 与 Windows 上测试。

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

- 七个技能：设计文档先行、并行评审群、多顾问决策、提示词生成、仓库同步简报、最小实现、失败修复
- 无人值守 build-loop：plan/scout/spec/research/build/measure/refute/merge/arbiter/fix 分阶段子代理流水线
- 31/31 评测用例通过，附有无插件对比与触发率测量方法
- 技能按任务形态主动触发，各带 when-not-to-use 边界

## 适用场景

- 在新功能动手前生成设计文档与 API 契约
- 对 diff 做多评审员并行代码评审并输出排序报告
- 让无人值守循环逐行完成 TODO_WORKFLOW.md 中的构建任务
- 为交给其他 agent 的任务生成严格提示词

## 场景标签

`多智能体` `提示工程` `工作流自动化` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Seven Claude Code skills and a build loop, measured with and without the plugin.
> L12: ## ◢ Install
> L39: `alon-skills` holds seven skills and one unattended build loop, tuned to one consistent working style: model-first,

## 星数曲线

```mermaid
xychart-beta
    title "alonbaron/claude-skills 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `aad525a8964a` · [字段定义](../../DATASET.md)*
