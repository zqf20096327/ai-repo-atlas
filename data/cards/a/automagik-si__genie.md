# automagik-si/genie

⭐ 355 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/automagik-si/genie) · [官网](https://docs.automagik.si/t/genie) · 组织维护

**给开发者的 CLI 编码 agent 工作流：从需求到 PR**

Genie 是 Automagik 旗下的 Apache-2.0 CLI 工具，围绕一个任务到 PR 的流程提供 10 个技能与 5 个保存工作流：brainstorm 产出设计文档、wish 在隔离 worktree 中执行任务并打开 PR、review 由未参与实现的 agent 按评审门控给出 SHIP/FIX-FIRST/BLOCKED、council 独立压力测试决策。设计与计划以 markdown 存入仓库 git，任务状态保存在每仓库一个 SQLite 文件中并以 kanban 展示。安装为签名单一二进制，支持 Linux 与 Apple Silicon macOS，不支持 Windows；合并决定保留在用户手中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个技能（brainstorm/wish/review/council/fix 等）+ 5 个保存工作流
- 每个门控由未参与实现的独立 agent 执行评审
- 设计、计划与判定以 markdown 存入 git，任务状态存于 SQLite 并可 kanban 查看
- cosign 签名 + SLSA 出处，genie update 离线校验发布

## 适用场景

- 把一个已决定的任务从需求推进到可合并的 PR
- 为大任务先做设计评审与计划评审再分派并行执行
- 对架构决策做多方视角的压力测试而不改动代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Give `/wish` one decided task. It checks that the task fits, builds it in its own worktree, runs your repository's 
> L64: A saved workflow is a Claude Code script for a procedure worth running the same way twice. `genie install` and `gen
> L150: Genie is Apache-2.0 open source and part of Automagik — open building blocks that put your own agents to work. Use

## 星数曲线

```mermaid
xychart-beta
    title "automagik-si/genie 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-23", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 351 --> 356
    line [352, 353, 352, 354, 355, 355]
```

2026-12-04 352 → 2027-01-02 355（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d53ac6e77180` · [字段定义](../../DATASET.md)*
