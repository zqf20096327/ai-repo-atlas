# huangwb8/skills

⭐ 52 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/huangwb8/skills) · 个人维护 · 中文 README

**为 Claude Code 与 Codex 用户提供可复用 Skill 集合与开发流水线**

面向 Claude Code 与 Codex 宿主的 Agent Skill 工程化项目，由三部分组成：17 个可直接安装的生产 Skill（测试、多 Agent 协作、Prompt 优化、科研绘图、Git 操作等）、串起开发→测试→文档→安装→反馈的流水线，以及执行内核 bsk（任务阶段管理、自动检查、证据记录、事件账本、执行重放）。配套 BSI 提供 Ed25519 签名发行与严格安装。安装器支持远程 bootstrap 与本地 git clone 两种途径，Kernel 仅依赖 PyYAML。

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

- 17 个生产 Skill 覆盖测试、协作、绘图、Git 与治理方向
- bsk 内核提供任务阶段管理、检查、证据记录与执行重放
- BSI 提供 Ed25519 签名发行、文件验证与精确依赖锁定
- 支持远程 bootstrap（Python 3.8+）与本地安装（3.11+）两种途径

## 适用场景

- 为 Claude Code/Codex 安装一套现成的通用 Skill
- 把多个 Skill 的开发、测试和发布流程规范化
- 对 Agent 任务执行过程做检查、审计和重放

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: 一套遵循 Agent Skills 开放标准 的可复用 Skill 集合、开发流水线，以及帮助检查和追踪 Skill 执行过程的工具。
> L14: Bensz Agent Skills 项目把 Skill 的创建、测试、文档、安装与发布连成可复用的工程流程；更进一步，执行内核`bensz-skill-kernel`（简称BSK）尝试回答：当 Skill 成为 Agent 系统
> L22: - **可直接使用的通用 Skills**：覆盖自动测试、多 Agent 协作、并行工作区、Prompt 优化、科研绘图、Git 操作、安装、文档和缺陷反馈。

## 星数曲线

```mermaid
xychart-beta
    title "huangwb8/skills 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-10", "2026-12-26"]
    y-axis "stars" 49 --> 53
    line [50, 51, 52, 52]
```

2026-11-27 50 → 2026-12-26 52（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c8b70e4e88d1` · [字段定义](../../DATASET.md)*
