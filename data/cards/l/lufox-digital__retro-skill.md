# lufox-digital/retro-skill

⭐ 36 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/lufox-digital/retro-skill) · [官网](https://github.com/netresearch/retro-skill) · 组织维护

**给 AI 编码代理做会话复盘的 Claude Code 技能**

以 `/retro` 命令运行的 Claude Code 插件/技能，读取代理会话转录并做复盘：先用确定性脚本解析 21 种机械信号（工具错误、重试簇、用户纠正等），再由 LLM 补充 24 种推断信号并过滤误报，输出不超过 10 条按去向分组的可执行提案。提案路由到七个目的地（全局规则、项目规则、技能 PR、检查点、harness 产物等），执行前检查既有授权，未覆盖的决策交由用户。支持六种模式，含跨会话审计与结果回放。依赖 uv、jq、git 等工具。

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

- 分层管线：确定性预扫描 21 信号 + LLM 富集 24 信号，LLM 为主分类器
- 提案路由到七个目的地，按'谁拥有真相'原则分配
- 六种模式：Sweep/Spotlight/Outcome/Audit/Promote/Done
- 每次最多返回 10 条提案，变更前检查授权、人未覆盖时介入决策

## 适用场景

- 在 Claude Code 会话结束时复盘摩擦点并沉淀为规则
- 把记忆文件中堆积的笔记提升到规范归属文件
- 按月回放历史会话，检查决策是否真正产生效果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **LLM-driven session retrospection for AI coding agents: runs in Claude Code and Codex, and reads opencode sessions 
> L19: In the terms used elsewhere: `/retro` is a blameless postmortem and lessons-learned loop for agentic coding session

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/retro-skill 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-12-05 33 → 2026-12-15 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `85d74b88f29b` · [字段定义](../../DATASET.md)*
