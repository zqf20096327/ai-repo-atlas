# rafagomes/ai-workflow

⭐ 10 · Shell · MIT · 推送 2026-12-06 · [GitHub](https://github.com/rafagomes/ai-workflow) · 个人维护

**给 Claude Code 用的规范驱动开发工作流插件：agent 按规范实现并由独立 agent 审查 PR**

以 Claude Code 插件形式分发的规范驱动、trunk-based 交付工作流，含 15 个命名空间化技能（/wf:spec、/wf:feature、/wf:pr 等），覆盖从产品访谈、架构文档到合并 PR 的流程。核心机制包括：只读、全新上下文的 reviewer agent 自行运行项目检查并给出 PASS/FIX_REQUIRED 与风险分级（T0-T2）；PreToolUse hook 阻止 --no-verify、强推主干等操作；写者与审查者分离。同类技能亦可在 OpenAI Codex 中运行（经 codex plugin 或 install.sh --codex 安装）。依赖 Claude Code 与 gh CLI。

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

- 15 个 /wf: 命名空间技能，覆盖 PRD、架构、威胁模型、规范切片到 PR 全流程
- 只读全新上下文 reviewer agent，自行运行检查并输出 PASS/FIX_REQUIRED 与风险分级
- PreToolUse hook 拦截 --no-verify、强推主干、删主干等 Bash 命令
- 同一套技能兼容 OpenAI Codex（CLI 与桌面端），提供 --codex 安装器

## 适用场景

- 按规范驱动流程让 agent 实现功能并自动送独立审查
- 遗留代码库无文档时先探索生成架构文档再拆分规范开发
- 用 --supervised 模式逐 PR 人工合并地无人值守交付路线图

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  A spec-driven, trunk-based delivery workflow for Claude Code.
> L79: |**15 skills**|One per step, from the first product interview to the merged pull request. All namespaced `/wf:<name
> L81: |**Guardrail hooks**|A `PreToolUse` hook on Bash blocks `--no-verify`, force-pushing or deleting the trunk, and `gh

## 星数曲线

```mermaid
xychart-beta
    title "rafagomes/ai-workflow 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-07 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `be7f9945ed80` · [字段定义](../../DATASET.md)*
