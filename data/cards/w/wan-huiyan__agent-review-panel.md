# wan-huiyan/agent-review-panel

⭐ 40 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/wan-huiyan/agent-review-panel) · 个人维护

**Claude Code 插件：4–6 个评审 Agent 辩论后由裁判裁决代码与方案**

以 Claude Code 插件形式提供的多 Agent 评审工具：4–6 个不同立场的评审者先独立评估用户的代码、计划或文档，再相互辩论，由独立裁判基于证据裁决分歧，输出 Markdown 报告、过程日志与交互式 HTML 看板三个文件。仅运行在 Claude Code 各表面（CLI/IDE 扩展/Desktop Code 标签）与 Claude Agent SDK 上，评审模型为 Opus，单次运行约 6–15 分钟。报告在辩论缺失、阶段跳过或预算模式下须标注弱化运行；README 声明基准测试已备好但未运行，且有 VoltAgent 专家 Agent 可选升级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 4–6 个多立场评审者独立评审后辩论，裁判步裁决分歧
- 输出三件套：报告 md、过程逐字日志、交互式 HTML 看板
- 弱化运行强制标注（[NO-DEBATE]/COMPRESSED RUN/[BUDGET-MODE]）
- 可选 VoltAgent 专家 Agent 将角色升级为领域专家

## 适用场景

- 高风险架构决策前获取多个独立视角的评审
- 安全敏感代码的红队式压力测试
- 需要必须准确的文档做多方评审
- 用 plan-review-integrator 将评审发现落回计划

## 场景标签

`Agent 框架` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: # Agent Review Panel: multi-agent code and plan review for Claude Code
> L5: **4–6 AI reviewers independently evaluate your code, plan, or docs, debate each other's findings, then a judge resol
> L15: > Runs only on Claude Code surfaces (CLI, IDE extension, Desktop "Code" tab) and the Claude Agent SDK. Does not wor

## 星数曲线

```mermaid
xychart-beta
    title "wan-huiyan/agent-review-panel 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-05", "2026-12-24", "2026-12-25"]
    y-axis "stars" 36 --> 41
    line [37, 38, 39, 40, 40]
```

2026-11-26 37 → 2026-12-25 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b69c55579369` · [字段定义](../../DATASET.md)*
