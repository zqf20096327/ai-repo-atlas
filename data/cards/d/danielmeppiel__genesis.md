# danielmeppiel/genesis

⭐ 97 · Python · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/danielmeppiel/genesis) · [官网](https://danielmeppiel.github.io/genesis/) · 个人维护

**为 AI 编码 agent 系统做架构设计的 Markdown 技能库**

Genesis 是一个以 agent 技能形式分发的架构设计层：将软件架构师角色移植到以 LLM 为运行时的 agent 系统中，提供六类命名原语、36 个设计/架构/重构模式及八步设计流程，在写入任何文件前输出命名模式、执行图、验收测试与书面计划。通过 npx skills 零全局安装，以 /genesis 命令在 Claude Code、Cursor、Codex、OpenCode、GitHub Copilot 等 41+ harness 中调用；Runtimes 表列出各 harness 的文件格式映射。附五个完整设计示例，技能本体 Apache 2.0，配套手册 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六类跨 harness 通用原语与 23+9+4 模式目录
- /genesis 命令产出执行图、验收测试与书面计划
- 技能本体 Apache 2.0，可在 41+ agent harness 中加载
- 五份含模式选择与拒绝理由的完整示例

## 适用场景

- 为 PR 审查、发布说明等任务设计多 agent 技能架构
- 重构漂移的指令文件与技能，偿还 prompt 债务
- 跨不同 agent harness 保持技能设计可移植

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Genesis ports the software architect's role to agentic systems -- decomposition, contracts, and cross-cutting con
> L42: After install, summon the skill in your agent (Claude Code, Cursor, GitHub Copilot, OpenCode, Codex) by typing `/ge
> L113: Every harness implements the same six concepts under different folder names. Genesis names them once so the vocabu

## 星数曲线

```mermaid
xychart-beta
    title "danielmeppiel/genesis 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 75 --> 99
    line [77, 79, 80, 81, 82, 83, 85, 91, 92, 93, 94, 96, 97, 97]
```

2026-11-07 77 → 2026-12-07 97（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `9b994545d1a6` · [字段定义](../../DATASET.md)*
