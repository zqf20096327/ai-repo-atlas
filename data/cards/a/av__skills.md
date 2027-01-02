# av/skills

⭐ 31 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/av/skills) · [官网](https://github.com/av/skills) · 个人维护

**为编程 Agent 提供编排/代码质量/写作类技能库**

由个人维护的 28 个 Agent 技能集合，面向 Claude Code、Codex、OpenCode、Cursor 等编程 Agent，通过 npx skills 命令按需安装到项目或用户目录。技能分四类：编排与自主工作（workgraph 有向图编排、timeboxed-iterating 定时迭代）、代码质量与测试（bugbash/bughunt 排查流水线）、写作与研究（article-factory 长文生产流水线）、本地 LLM（配合 Harbor 运行本地模型）。手动安装需复制整个技能文件夹，仅复制 SKILL.md 会导致部分技能不完整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个技能，覆盖编排、代码质量、写作研究与本地 LLM 四类
- workgraph/workmachine 提供子 Agent 图编排与状态机执行模式
- 支持 npx skills add 按需安装单个或全部技能，可指定目标 Agent
- run-llms/pull-llamacpp-model 技能配合 Harbor 运行本地 LLM

## 适用场景

- 让编程 Agent 以编排方式执行多步骤任务
- 对项目做自动化 bug 排查与集成测试
- 用编排流水线生产长文与研究档案
- 在本地环境运行和管理 LLM 模型

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L6: A library of agent skills by @av for **Claude Code**, **Codex**, **OpenCode**, **Cursor** and other coding agents — 
> L11: npx skills add av/skills --skill <name>
> L34:  &nbsp;**workgraph** — Orchestrate work as a cyclic directed graph of subagent-executed nodes with transition crite

## 星数曲线

```mermaid
xychart-beta
    title "av/skills 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-20", "2026-12-27", "2027-01-02"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-12-04 29 → 2027-01-02 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `91cec3306599` · [字段定义](../../DATASET.md)*
