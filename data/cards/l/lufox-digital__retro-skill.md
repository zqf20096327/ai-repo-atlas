# lufox-digital/retro-skill

⭐ 37 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/lufox-digital/retro-skill) · [官网](https://github.com/netresearch/retro-skill) · 组织维护

**Claude Code 会话复盘技能：分析摩擦点并固化经验到合适位置**

以 Claude Code 插件形式分发的 /retro 技能，读取会话 transcript，对指令、知识、工具、环境与协作五类摩擦做一次全量复盘，为每个候选给出提案或处置结论。六种模式覆盖会话扫描、问题聚焦、事后结果回放、跨会话架构审计、记忆上移与完成度门禁。学习成果路由到七个目的地（全局/项目规则、技能 PR、checkpoint、harness 产物等），由人审批后落地，无微调。需要 Claude Code、uv（Python≥3.11）、jq、git 等依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种模式：Sweep/Spotlight/Outcome/Audit/Promote/Done
- 确定性预扫描 22 类信号 + LLM 分类两层流水线
- 七目的地路由：规则、技能 PR、checkpoint、harness 产物
- 授权校验：已有 mandate 覆盖的变更直接执行，其余交由人决策

## 适用场景

- 编码 agent 会话结束后复盘摩擦并沉淀为持久规则
- 把散落本地的记忆条目上移到规范的所有者文件
- 按月回放历史会话的实际产出结果（revert/PR 拒绝/CI 失败）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **LLM-driven session retrospection for AI coding agents: runs in Claude Code and Codex, and reads opencode sessions 
> L19: In the terms used elsewhere: `/retro` is a blameless postmortem and lessons-learned loop for agentic coding session
> L43: |Claude Code|The host that runs the plugin and the `/retro` command|

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/retro-skill 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-28"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-12-05 33 → 2026-12-28 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7fa813007aea` · [字段定义](../../DATASET.md)*
