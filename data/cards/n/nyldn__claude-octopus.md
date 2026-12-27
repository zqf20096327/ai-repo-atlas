# nyldn/claude-octopus

⭐ 4,619 · Shell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**多模型共识门插件：给开发者的代码审查/交付加多 LLM 交叉验证**

Claude Code 插件与跨宿主 CLI：将同一任务分发到多个模型家族（内置 Claude Code 宿主 + 12 个外部 provider 集成），收集带归因的判定并以 75% 共识门决定是否通过，覆盖代码审查、PR 门禁、多模型议事会、四阶段 Double Diamond 生命周期等 49 条命令、64 项技能。默认休眠，仅手动 /octo:* 调用；支持 budget/standard/premium 成本模式与花费上限。要求 Claude Code v2.1.346+、Node 20+ 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3+ 模型家族并行派发与 75% 共识门，分歧直接呈现在报告中
- fail-closed 归因：记录每个 provider 的贡献/降级/超时（octopus agent-summary）
- GitHub Actions PR 共识门 Action，可设通过阈值
- 31 个专家 persona、49 命令、64 技能，支持 hook-free 清单

## 适用场景

- 合并前让多个模型家族交叉审查 PR 并要求共识通过
- 用多模型议事会做架构决策与技术选型
- 按 Double Diamond 四阶段流程跑带共识门的完整开发任务
- 对代码做多模型 OWASP 安全审计

## 场景标签

`代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity 
> L13: **Claude-native first, Octopus for escalation.** Use Claude-native `/init`, `/review`, and `/security-review` for o
> L121: Single-model reviews share correlated blind spots. Octopus dispatches independent model families in parallel (for 

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4502 --> 4627
    line [4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570, 4578, 4580, 4587, 4588, 4591, 4595, 4601, 4603, 4606, 4613, 4616, 4617]
```

2026-11-28 4,512 → 2026-12-27 4,617（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9dc9cf2d2df7` · [字段定义](../../DATASET.md)*
