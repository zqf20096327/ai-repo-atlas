# ericrisco/rsc-harness

⭐ 707 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/ericrisco/rsc-harness) · [官网](https://ericrisco.github.io/rsc-harness/) · 个人维护

**为 AI 编码助手统一装配项目知识、技能与规则的 CLI harness**

rsc-harness 是一个 npm CLI，围绕用户已有的 AI 编码助手（Claude Code、Codex 等 19 个目标）装配项目级 harness：本地 02-DOCS/ 知识库、01-TOOLS/ 工具连接约定、273 个可选技能的按需渐进加载，以及 provider 特定 hooks 与工作规则。安装流程先读取项目证据、生成带 SHA-256 id 的安装计划，用户确认后才写入；支持 Answer/FTD/ASDD 三种工作车道与团队协作约定（main 保护、agent 工作区隔离）。hooks 强制执行仅限 Claude Code，其余助手以技能与记忆形式承载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计划先行：onboard 生成可审查的组件清单（Selected/Deferred/Excluded），确认后才写入
- 273 个技能单一存储 + 各助手 symlink 复用，按需渐进加载
- 三种工作车道（只读 Answer、FTD、ASDD）由 agent 每轮显式声明
- Claude Code hooks 拒绝 main 提交、危险命令确认与强制特性文档

## 适用场景

- 让多个 AI 助手共享同一份项目知识与工作规则
- 为项目按证据挑选并安装所需技能，避免手工堆砌提示词
- 多人多会话协作时约束 agent 的分支与提交行为

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L13: Keep your project knowledge, skills and working rules together across the assistants you already use.
> L91: You keep your editor, model and existing project. rsc supplies the harness around them. Provider
> L196: The unit of installation is **one skill**: install `fastapi` without ever pulling `go`. Two faces

## 星数曲线

```mermaid
xychart-beta
    title "ericrisco/rsc-harness 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 217 --> 751
    line [261, 557, 578, 586, 594, 605, 607, 611, 615, 624, 634, 637, 642, 643, 648, 656, 668, 673, 676, 679, 681, 691, 698, 705, 707, 707]
```

2026-11-06 261 → 2026-12-06 707（+446）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `5a48795ccc9e` · [字段定义](../../DATASET.md)*
