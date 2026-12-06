# Till3005/devin-pstack

⭐ 42 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Till3005/devin-pstack) · 个人维护

**为 Devin 移植的 62 个工程 agent 技能与 2 个子代理配置**

将 Lauren Tan 的 Cursor agent 技能集 pstack 移植为 Devin 插件，含 62 个技能、2 个子代理配置与 25 个 playbook。云会话使用云原生工具；本地（Desktop/CLI）路径提供 worktree 隔离的子代理 fan-out、launchd 调度的无人值守运行、Docker/seatbelt 隔离、gh 驱动的 PR 循环与本地会话回溯。脚本安装后技能以斜杠命令形式在会话内使用。声明为非官方社区移植，Windows 平台覆盖为已知缺口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 62 个技能 + 2 个子代理配置 + 25 个 playbook，含编排、验证、讲解三类
- 本地 fan-out 子代理默认 worktree 隔离，可用 Docker/seatbelt 加强隔离
- launchd 调度的 headless 无人值守与通宵运行（macOS）
- gh 驱动的 PR 监控与评审分诊循环

## 适用场景

- 让 Devin 会话按既定工程流程执行重构、发货、PR 看护
- 多子代理并行探索任务并汇总为单一报告
- 在本地无人值守通宵运行长任务并保留决策痕迹
- 对代码 diff 做多角度对抗性评审与 slop 清理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: pstack is Lauren Tan (@poteto)'s public set of agent skills for Cursor — 65 skills encoding how she works: fan-out 
> L70: **62 skills + 2 subagent profiles + 25 playbooks** — skills in `skills/`, profiles in `agents/`, playbooks under `s
> L5:  Lauren Tan's pstack engineering skills, re-derived for Devin.

## 星数曲线

```mermaid
xychart-beta
    title "Till3005/devin-pstack 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 36 --> 43
    line [37, 40, 42]
```

2026-12-04 37 → 2026-12-06 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `d5f5b766905b` · [字段定义](../../DATASET.md)*
