# whutlichao/orchestra-auto

⭐ 16 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/whutlichao/orchestra-auto) · 个人维护 · 中文 README

**在 Orca 上以监督循环运行 Matt Pocock 工程技能链的 Agent Skill**

一个 Agent Skill：将 grill-with-docs、to-spec、to-tickets、implement/implement-spec、code-review 组成的工程技能链在 Orca 编排上作为单条受监督循环运行。协调器把每一步派发到独立 worktree 的 worker，按 R0–R16 路由门分类请求，按工单类型校验交付物（tdd、code-review、diff 检查），授权后合并 PR；决策类问题回到用户。提供中英双语言包、本地进度仪表盘（Python 3 stdlib）与 59 个 prompt 级评测场景。依赖 Orca CLI 与 Matt Pocock 技能，声明与 Matt Pocock 无关联。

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

- R0–R16 路由门分类请求，worker 在独立顶层 worktree 中执行
- 门控与升级机制：范围/凭证/不可逆操作等决策回传用户
- 中英两个独立技能包，脚本与工作流规则一致
- 本地只读进度仪表盘与 59 个 prompt 级评测场景

## 适用场景

- 以规格驱动流程跑通从想法到工单到实现到评审的链路
- 让多个 worker 在独立 worktree 中并行执行各步骤并按门控合并
- 为技能链工作流补充离线测试与评测场景

## 场景标签

`多智能体` `编码 Agent` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: An Agent Skill that runs Matt Pocock's engineering skill chain on Orca as one supervised loop. Say what you want onc
> L45: - **Orca** with a reachable CLI (`ORCA_CLI_COMMAND`, `orca`, `orca-dev`, or `orca-ide`) and enabled TUI worker agen

## 星数曲线

```mermaid
xychart-beta
    title "whutlichao/orchestra-auto 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-18", "2026-12-23", "2026-12-27"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-11-28 14 → 2026-12-27 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a8a9fc1dcf2c` · [字段定义](../../DATASET.md)*
