# Till3005/devin-pstack

⭐ 50 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Till3005/devin-pstack) · 个人维护

**为 Devin 移植的 pstack 工程 agent 技能包（63 技能+25 手册）**

将 Lauren Tan 的 pstack agent 技能集从 Cursor 移植到 Devin 的社区插件：包含 63 个技能、2 个子代理配置、25 个 playbook 和 24 条命名工程原则，覆盖子代理扇出、对抗性评审、diff 去噪、验证式工作流与 PR 看护等。Cloud 会话沿用云端原生工具；Desktop/CLI 本地路径支持 worktree 隔离、seatbelt/Docker 沙箱、launchd 计划任务的无头无人值守运行和本地会话回溯。README 注明多项功能尚未经线上实测。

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

- 63 个技能 + 2 个子代理配置 + 25 个 playbook + 24 条工程原则
- 子代理扇出（/swarm）与对抗性多角度评审（/interrogate）
- launchd 计划任务支持无人值守过夜运行（Desktop/CLI 本地路径）
- 本地会话数据库适配器支持只读工作区范围内的会话回溯

## 适用场景

- 在 Devin 会话中用既有工程风格执行重构、发 PR、看护 CI
- 多个子代理并行处理一个任务并汇总成单一报告
- 无人值守夜间运行长时任务并保留可审查决策日志
- 在提交设计前做多角度对抗性评审

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L19: pstack is Lauren Tan (@poteto)'s public set of agent skills for Cursor — 65 skills encoding how she works: fan-out 
> L21: **devin-pstack is not a find-and-replace port.** In a Cloud session it uses cloud-native tools unchanged. On Devin 

## 星数曲线

```mermaid
xychart-beta
    title "Till3005/devin-pstack 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18"]
    y-axis "stars" 36 --> 51
    line [37, 40, 42, 43, 44, 45, 50]
```

2026-12-04 37 → 2026-12-18 50（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `1ca760b36198` · [字段定义](../../DATASET.md)*
